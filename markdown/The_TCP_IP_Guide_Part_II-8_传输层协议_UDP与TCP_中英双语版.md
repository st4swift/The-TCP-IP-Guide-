# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第八部分：TCP/IP 传输层协议（UDP 与 TCP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-8: TCP/IP Transport Layer Protocols — Chapters 42–49 (pp. 762–895)

## Table of Contents / 目录

- [Part II-8: TCP/IP Transport Layer Protocols / 第 II-8 部分：TCP/IP 传输层协议](#part-ii-8-tcpip-transport-layer-protocols-第-ii-8-部分tcpip-传输层协议)
- [Chapter 42: Overview and Comparison of TCP and UDP / 第 42 章：TCP 与 UDP 概述及比较](#chapter-42-overview-and-comparison-of-tcp-and-udp-第-42-章tcp-与-udp-概述及比较)
  - [Two Protocols for TCP/IP Transport Layer Requirements / 满足 TCP/IP 传输层需求的两种协议](#two-protocols-for-tcpip-transport-layer-requirements-满足-tcpip-传输层需求的两种协议)
  - [Applications of TCP and UDP / TCP 与 UDP 的应用](#applications-of-tcp-and-udp-tcp-与-udp-的应用)
    - [TCP Applications / TCP 应用](#tcp-applications-tcp-应用)
    - [UDP Applications / UDP 应用](#udp-applications-udp-应用)
  - [Summary Comparison of UDP and TCP / UDP 与 TCP 对比总结](#summary-comparison-of-udp-and-tcp-udp-与-tcp-对比总结)
- [Chapter 43: TCP and UDP Addressing: Ports and Sockets / 第 43 章：TCP 与 UDP 寻址：端口与套接字](#chapter-43-tcp-and-udp-addressing-ports-and-sockets-第-43-章tcp-与-udp-寻址端口与套接字)
  - [TCP/IP Processes, Multiplexing, and Client/Server Application Roles / TCP/IP 进程、复用及客户端/服务器应用角色](#tcpip-processes-multiplexing-and-clientserver-application-roles-tcpip-进程复用及客户端服务器应用角色)
    - [Multiplexing and Demultiplexing / 复用与解复用](#multiplexing-and-demultiplexing-复用与解复用)
    - [TCP/IP Client Processes and Server Processes / TCP/IP 客户端进程与服务器进程](#tcpip-client-processes-and-server-processes-tcpip-客户端进程与服务器进程)
  - [TCP/IP Ports: TCP/UDP Addressing / TCP/IP 端口：TCP/UDP 寻址](#tcpip-ports-tcpudp-addressing-tcpip-端口tcpudp-寻址)
    - [Multiplexing and Demultiplexing Using Ports / 使用端口进行复用与解复用](#multiplexing-and-demultiplexing-using-ports-使用端口进行复用与解复用)
    - [Source Port and Destination Port Numbers / 源端口号与目标端口号](#source-port-and-destination-port-numbers-源端口号与目标端口号)
    - [Summary of Port Use for Datagram Transmission and Reception / 数据报收发过程中端口使用总结](#summary-of-port-use-for-datagram-transmission-and-reception-数据报收发过程中端口使用总结)
  - [TCP/IP Application Assignments and Server Port Number Ranges / TCP/IP 应用分配与服务器端口号范围](#tcpip-application-assignments-and-server-port-number-ranges-tcpip-应用分配与服务器端口号范围)
    - [Reserved Port Numbers / 保留端口号](#reserved-port-numbers-保留端口号)
    - [TCP/UDP Port Number Ranges / TCP/UDP 端口号范围](#tcpudp-port-number-ranges-tcpudp-端口号范围)
  - [TCP/IP Client (Ephemeral) Ports and Client/Server Application Port Use / TCP/IP 客户端（临时）端口与客户端/服务器应用端口使用](#tcpip-client-ephemeral-ports-and-clientserver-application-port-use-tcpip-客户端临时端口与客户端服务器应用端口使用)
    - [Ephemeral Port Number Assignment / 临时端口号的分配](#ephemeral-port-number-assignment-临时端口号的分配)
    - [Ephemeral Port Number Ranges / 临时端口号范围](#ephemeral-port-number-ranges-临时端口号范围)
    - [Port Number Use During a Client/Server Exchange / 客户端/服务器交换过程中的端口号使用](#port-number-use-during-a-clientserver-exchange-客户端服务器交换过程中的端口号使用)
  - [TCP/IP Sockets and Socket Pairs: Process and Connection Identification / TCP/IP 套接字与套接字对：进程与连接标识](#tcpip-sockets-and-socket-pairs-process-and-connection-identification-tcpip-套接字与套接字对进程与连接标识)
  - [Common TCP/IP Applications and Well-Known and Registered Port Numbers / 常见 TCP/IP 应用与熟知及注册端口号](#common-tcpip-applications-and-well-known-and-registered-port-numbers-常见-tcpip-应用与熟知及注册端口号)
- [Chapter 44: TCP/IP User Datagram Protocol (UDP) / 第 44 章：TCP/IP 用户数据报协议（UDP）](#chapter-44-tcpip-user-datagram-protocol-udp-第-44-章tcpip-用户数据报协议udp)
  - [UDP Overview, History, and Standards / UDP 概述、历史与标准](#udp-overview-history-and-standards-udp-概述历史与标准)
  - [UDP Operation / UDP 运行机制](#udp-operation-udp-运行机制)
    - [What UDP Does / UDP 做什么](#what-udp-does-udp-做什么)
    - [What UDP Does Not Do / UDP 不做什么](#what-udp-does-not-do-udp-不做什么)
  - [UDP Message Format / UDP 消息格式](#udp-message-format-udp-消息格式)
  - [UDP Common Applications and Server Port Assignments / UDP 常见应用程序与服务器端口分配](#udp-common-applications-and-server-port-assignments-udp-常见应用程序与服务器端口分配)
    - [Why Some TCP/IP Applications Use UDP / 为什么某些 TCP/IP 应用程序使用 UDP](#why-some-tcpip-applications-use-udp-为什么某些-tcpip-应用程序使用-udp)
    - [Common UDP Applications and Server Port Use / 常见 UDP 应用程序与服务器端口使用](#common-udp-applications-and-server-port-use-常见-udp-应用程序与服务器端口使用)
    - [Applications That Use Both UDP and TCP / 同时使用 UDP 和 TCP 的应用程序](#applications-that-use-both-udp-and-tcp-同时使用-udp-和-tcp-的应用程序)
- [Chapter 45: TCP Overview, Functions, and Characteristics / 第 45 章：TCP 概述、功能与特性](#chapter-45-tcp-overview-functions-and-characteristics-第-45-章tcp-概述功能与特性)
  - [TCP Overview, History, and Standards / TCP 概述、历史与标准](#tcp-overview-history-and-standards-tcp-概述历史与标准)
    - [TCP History / TCP 历史](#tcp-history-tcp-历史)
    - [Overview of TCP Operation / TCP 运行概述](#overview-of-tcp-operation-tcp-运行概述)
    - [TCP Standards / TCP 标准](#tcp-standards-tcp-标准)
  - [TCP Functions / TCP 功能](#tcp-functions-tcp-功能)
    - [Functions That TCP Performs / TCP 执行的功能](#functions-that-tcp-performs-tcp-执行的功能)
    - [Functions That TCP Doesn’t Perform / TCP 不执行的功能](#functions-that-tcp-doesnt-perform-tcp-不执行的功能)
  - [TCP Characteristics / TCP 特性](#tcp-characteristics-tcp-特性)
    - [The Robustness Principle / 健壮性原则](#the-robustness-principle-健壮性原则)
- [Chapter 46: Transmission Control Protocol (TCP) Fundamentals and General Operation / 第 46 章：传输控制协议（TCP）基础与常规运行](#chapter-46-transmission-control-protocol-tcp-fundamentals-and-general-operation-第-46-章传输控制协议tcp基础与常规运行)
  - [TCP Data Handling and Processing / TCP 数据处理](#tcp-data-handling-and-processing-tcp-数据处理)
    - [Increasing the Flexibility of Application Data Handling: TCP’s Stream Orientation / 提高应用数据处理的灵活性：TCP 的面向流特性](#increasing-the-flexibility-of-application-data-handling-tcps-stream-orientation-提高应用数据处理的灵活性tcp-的面向流特性)
    - [TCP Data Packaging: Segments / TCP 数据封装：报文段](#tcp-data-packaging-segments-tcp-数据封装报文段)
    - [TCP Data Identification: Sequence Numbers / TCP 数据标识：序列号](#tcp-data-identification-sequence-numbers-tcp-数据标识序列号)
    - [The Need for Application Data Delimiting / 应用数据定界的必要性](#the-need-for-application-data-delimiting-应用数据定界的必要性)
  - [TCP Sliding Window Acknowledgment System / TCP 滑动窗口确认系统](#tcp-sliding-window-acknowledgment-system-tcp-滑动窗口确认系统)
    - [The Problem with Unreliable Protocols: Lack of Feedback / 不可靠协议的问题：缺乏反馈](#the-problem-with-unreliable-protocols-lack-of-feedback-不可靠协议的问题缺乏反馈)
    - [Providing Basic Reliability Using Positive Acknowledgment with Retransmission (PAR) / 使用带重传的肯定确认（PAR）提供基本可靠性](#providing-basic-reliability-using-positive-acknowledgment-with-retransmission-par-使用带重传的肯定确认par提供基本可靠性)
    - [Improving PAR / 改进 PAR](#improving-par-改进-par)
    - [TCP’s Stream-Oriented Sliding Window Acknowledgment System / TCP 面向流的滑动窗口确认系统](#tcps-stream-oriented-sliding-window-acknowledgment-system-tcp-面向流的滑动窗口确认系统)
    - [Conceptual Division of TCP Transmission Stream into Categories / TCP 发送流的概念性分类](#conceptual-division-of-tcp-transmission-stream-into-categories-tcp-发送流的概念性分类)
    - [Sequence Number Assignment and Synchronization / 序列号分配与同步](#sequence-number-assignment-and-synchronization-序列号分配与同步)
    - [The Send Window and Usable Window / 发送窗口与可用窗口](#the-send-window-and-usable-window-发送窗口与可用窗口)
    - [Changes to TCP Categories and Window Sizes After Sending Bytes in the Usable Window / 发送可用窗口中的字节后 TCP 类别与窗口大小的变化](#changes-to-tcp-categories-and-window-sizes-after-sending-bytes-in-the-usable-window-发送可用窗口中的字节后-tcp-类别与窗口大小的变化)
    - [Processing Acknowledgments and Sliding the Send Window / 处理确认与滑动发送窗口](#processing-acknowledgments-and-sliding-the-send-window-处理确认与滑动发送窗口)
    - [Dealing with Missing Acknowledgments / 处理缺失的确认](#dealing-with-missing-acknowledgments-处理缺失的确认)
    - [More Information on TCP Sliding Windows / 关于 TCP 滑动窗口的更多信息](#more-information-on-tcp-sliding-windows-关于-tcp-滑动窗口的更多信息)
  - [TCP Ports, Connections, and Connection Identification / TCP 端口、连接与连接标识](#tcp-ports-connections-and-connection-identification-tcp-端口连接与连接标识)
  - [TCP Common Applications and Server Port Assignments / TCP 常见应用与服务器端口分配](#tcp-common-applications-and-server-port-assignments-tcp-常见应用与服务器端口分配)
- [Chapter 47: TCP Basic Operation: Connection Establishment, Management, and Termination / 第 47 章：TCP 基本操作：连接建立、管理与终止](#chapter-47-tcp-basic-operation-connection-establishment-management-and-termination-第-47-章tcp-基本操作连接建立管理与终止)
  - [TCP Operational Overview and the TCP Finite State Machine (FSM) / TCP 运行概述与 TCP 有限状态机（FSM）](#tcp-operational-overview-and-the-tcp-finite-state-machine-fsm-tcp-运行概述与-tcp-有限状态机fsm)
    - [Basic FSM Concepts / FSM 的基本概念](#basic-fsm-concepts-fsm-的基本概念)
    - [The Simplified TCP FSM / 简化的 TCP 有限状态机](#the-simplified-tcp-fsm-简化的-tcp-有限状态机)
  - [TCP Connection Preparation / TCP 连接准备](#tcp-connection-preparation-tcp-连接准备)
    - [Storing Connection Data: The Transmission Control Block (TCB) / 存储连接数据：传输控制块（TCB）](#storing-connection-data-the-transmission-control-block-tcb-存储连接数据传输控制块tcb)
    - [Active and Passive Opens / 主动打开与被动打开](#active-and-passive-opens-主动打开与被动打开)
    - [Preparation for Connection / 连接准备](#preparation-for-connection-连接准备)
  - [TCP Connection Establishment Process: The Three-Way Handshake / TCP 连接建立过程：三次握手](#tcp-connection-establishment-process-the-three-way-handshake-tcp-连接建立过程三次握手)
    - [Connection Establishment Functions / 连接建立的功能](#connection-establishment-functions-连接建立的功能)
    - [Control Messages Used for Connection Establishment: SYN and ACK / 用于连接建立的控制消息：SYN 与 ACK](#control-messages-used-for-connection-establishment-syn-and-ack-用于连接建立的控制消息syn-与-ack)
    - [Normal Connection Establishment: The Three-Way Handshake / 常规连接建立：三次握手](#normal-connection-establishment-the-three-way-handshake-常规连接建立三次握手)
    - [Simultaneous Open Connection Establishment / 同时打开连接建立](#simultaneous-open-connection-establishment-同时打开连接建立)
  - [TCP Connection Establishment Sequence Number Synchronization and Parameter Exchange / TCP 连接建立时的序列号同步与参数交换](#tcp-connection-establishment-sequence-number-synchronization-and-parameter-exchange-tcp-连接建立时的序列号同步与参数交换)
    - [Initial Sequence Number Selection / 初始序列号选择](#initial-sequence-number-selection-初始序列号选择)
    - [TCP Sequence Number Synchronization / TCP 序列号同步](#tcp-sequence-number-synchronization-tcp-序列号同步)
    - [TCP Parameter Exchange / TCP 参数交换](#tcp-parameter-exchange-tcp-参数交换)
  - [TCP Connection Management and Problem Handling / TCP 连接管理与问题处理](#tcp-connection-management-and-problem-handling-tcp-连接管理与问题处理)
    - [The TCP Reset Function / TCP 复位功能](#the-tcp-reset-function-tcp-复位功能)
    - [Handling Reset Segments / 处理复位报文段](#handling-reset-segments-处理复位报文段)
    - [Idle Connection Management and Keepalive Messages / 空闲连接管理与保活报文](#idle-connection-management-and-keepalive-messages-空闲连接管理与保活报文)
  - [TCP Connection Termination / TCP 连接终止](#tcp-connection-termination-tcp-连接终止)
    - [Requirements and Issues In Connection Termination / 连接终止的要求与问题](#requirements-and-issues-in-connection-termination-连接终止的要求与问题)
    - [Normal Connection Termination / 正常连接终止](#normal-connection-termination-正常连接终止)
    - [The TIME-WAIT State / TIME-WAIT 状态](#the-time-wait-state-time-wait-状态)
    - [Simultaneous Connection Termination / 同时连接终止](#simultaneous-connection-termination-同时连接终止)
- [Chapter 48: TCP Message Formatting and Data Transfer / 第 48 章：TCP 消息格式与数据传输](#chapter-48-tcp-message-formatting-and-data-transfer-第-48-章tcp-消息格式与数据传输)
  - [TCP Message (Segment) Format / TCP 消息（报文段）格式](#tcp-message-segment-format-tcp-消息报文段格式)
  - [TCP Checksum Calculation and the TCP Pseudo Header / TCP 校验和计算与 TCP 伪首部](#tcp-checksum-calculation-and-the-tcp-pseudo-header-tcp-校验和计算与-tcp-伪首部)
    - [Detecting Transmission Errors Using Checksums / 使用校验和检测传输差错](#detecting-transmission-errors-using-checksums-使用校验和检测传输差错)
    - [Increasing the Scope of Detected Errors: The TCP Pseudo Header / 扩大差错检测范围：TCP 伪首部](#increasing-the-scope-of-detected-errors-the-tcp-pseudo-header-扩大差错检测范围tcp-伪首部)
    - [Advantages of the Pseudo Header Method / 伪首部方法的优势](#advantages-of-the-pseudo-header-method-伪首部方法的优势)
  - [TCP Maximum Segment Size (MSS) / TCP 最大报文段长度（MSS）](#tcp-maximum-segment-size-mss-tcp-最大报文段长度mss)
    - [MSS Selection / MSS 的选择](#mss-selection-mss-的选择)
    - [TCP Default MSS / TCP 默认 MSS](#tcp-default-mss-tcp-默认-mss)
    - [Nondefault MSS Value Specification / 非默认 MSS 值的指定](#nondefault-mss-value-specification-非默认-mss-值的指定)
  - [TCP Sliding Window Data Transfer and Acknowledgment Mechanics / TCP 滑动窗口数据传输与确认机制](#tcp-sliding-window-data-transfer-and-acknowledgment-mechanics-tcp-滑动窗口数据传输与确认机制)
    - [Sliding Window Transmit and Receive Categories / 滑动窗口的发送与接收类别](#sliding-window-transmit-and-receive-categories-滑动窗口的发送与接收类别)
    - [Send (SND) and Receive (RCV) Pointers / 发送（SND）指针与接收（RCV）指针](#send-snd-and-receive-rcv-pointers-发送snd指针与接收rcv指针)
    - [TCP Segment Fields Used to Exchange Pointer Information / 用于交换指针信息的 TCP 报文段字段](#tcp-segment-fields-used-to-exchange-pointer-information-用于交换指针信息的-tcp-报文段字段)
    - [An Example of TCP Sliding Window Mechanics / TCP 滑动窗口机制示例](#an-example-of-tcp-sliding-window-mechanics-tcp-滑动窗口机制示例)
    - [Real-World Complications of the Sliding Window Mechanism / 滑动窗口机制在现实中的复杂情况](#real-world-complications-of-the-sliding-window-mechanism-滑动窗口机制在现实中的复杂情况)
  - [TCP Immediate Data Transfer: Push Function / TCP 立即数据传输：推送（Push）功能](#tcp-immediate-data-transfer-push-function-tcp-立即数据传输推送push功能)
  - [TCP Priority Data Transfer: Urgent Function / TCP 优先数据传输：紧急（Urgent）功能](#tcp-priority-data-transfer-urgent-function-tcp-优先数据传输紧急urgent功能)
- [Chapter 49: TCP Reliability and Flow Control Features / 第 49 章：TCP 可靠性与流量控制特性](#chapter-49-tcp-reliability-and-flow-control-features-第-49-章tcp-可靠性与流量控制特性)
  - [TCP Segment Retransmission Timers and the Retransmission Queue / TCP 报文段重传定时器与重传队列](#tcp-segment-retransmission-timers-and-the-retransmission-queue-tcp-报文段重传定时器与重传队列)
    - [Managing Retransmissions Using the Retransmission Queue / 使用重传队列管理重传](#managing-retransmissions-using-the-retransmission-queue-使用重传队列管理重传)
    - [Recognizing When a Segment Is Fully Acknowledged / 识别报文段何时得到完全确认](#recognizing-when-a-segment-is-fully-acknowledged-识别报文段何时得到完全确认)
  - [TCP Noncontiguous Acknowledgment Handling and Selective Acknowledgment (SACK) / TCP 非连续确认处理与选择性确认（SACK）](#tcp-noncontiguous-acknowledgment-handling-and-selective-acknowledgment-sack-tcp-非连续确认处理与选择性确认sack)
    - [Policies for Dealing with Outstanding Unacknowledged Segments / 处理未决未确认报文段的策略](#policies-for-dealing-with-outstanding-unacknowledged-segments-处理未决未确认报文段的策略)
    - [A Better Solution: Selective Acknowledgment (SACK) / 更好的解决方案：选择性确认（SACK）](#a-better-solution-selective-acknowledgment-sack-更好的解决方案选择性确认sack)
  - [TCP Adaptive Retransmission and Retransmission Timer Calculations / TCP 自适应重传与重传定时器计算](#tcp-adaptive-retransmission-and-retransmission-timer-calculations-tcp-自适应重传与重传定时器计算)
    - [Adaptive Retransmission Based on RTT Calculations / 基于 RTT 计算的自适应重传](#adaptive-retransmission-based-on-rtt-calculations-基于-rtt-计算的自适应重传)
    - [Acknowledgment Ambiguity / 确认二义性](#acknowledgment-ambiguity-确认二义性)
    - [Refinements to RTT Calculation and Karn’s Algorithm / RTT 计算的改进与 Karn 算法](#refinements-to-rtt-calculation-and-karns-algorithm-rtt-计算的改进与-karn-算法)
  - [TCP Window Size Adjustment and Flow Control / TCP 窗口大小调整与流量控制](#tcp-window-size-adjustment-and-flow-control-tcp-窗口大小调整与流量控制)
    - [Reducing Send Window Size to Reduce the Rate Data Is Sent / 减小发送窗口大小以降低数据发送速率](#reducing-send-window-size-to-reduce-the-rate-data-is-sent-减小发送窗口大小以降低数据发送速率)
    - [Reducing Send Window Size to Stop the Sending of New Data / 减小发送窗口大小以停止发送新数据](#reducing-send-window-size-to-stop-the-sending-of-new-data-减小发送窗口大小以停止发送新数据)
    - [Closing the Send Window / 关闭发送窗口](#closing-the-send-window-关闭发送窗口)
  - [TCP Window Management Issues / TCP 窗口管理问题](#tcp-window-management-issues-tcp-窗口管理问题)
    - [Problems Associated with Shrinking the TCP Window / 收缩 TCP 窗口相关的问题](#problems-associated-with-shrinking-the-tcp-window-收缩-tcp-窗口相关的问题)
    - [Reducing Buffer Size Without Shrinking the Window / 在不收缩窗口的情况下减小缓冲区大小](#reducing-buffer-size-without-shrinking-the-window-在不收缩窗口的情况下减小缓冲区大小)
    - [Handling a Closed Window and Sending Probe Segments / 处理已关闭窗口与发送探测报文段](#handling-a-closed-window-and-sending-probe-segments-处理已关闭窗口与发送探测报文段)
  - [TCP Silly Window Syndrome / TCP 糊涂窗口综合征](#tcp-silly-window-syndrome-tcp-糊涂窗口综合征)
    - [How Silly Window Syndrome Occurs / 糊涂窗口综合征是如何发生的](#how-silly-window-syndrome-occurs-糊涂窗口综合征是如何发生的)
  - [Silly Window Syndrome Avoidance Algorithms / 糊涂窗口综合征避免算法](#silly-window-syndrome-avoidance-algorithms-糊涂窗口综合征避免算法)
    - [Receiver SWS Avoidance / 接收方 SWS 避免](#receiver-sws-avoidance-接收方-sws-避免)
    - [Sender SWS Avoidance and Nagle’s Algorithm / 发送方 SWS 避免与 Nagle 算法](#sender-sws-avoidance-and-nagles-algorithm-发送方-sws-避免与-nagle-算法)
  - [TCP Congestion Handling and Congestion Avoidance Algorithms / TCP 拥塞处理与拥塞避免算法](#tcp-congestion-handling-and-congestion-avoidance-algorithms-tcp-拥塞处理与拥塞避免算法)
    - [Congestion Considerations / 拥塞考量](#congestion-considerations-拥塞考量)
    - [TCP Congestion-Handling Mechanisms / TCP 拥塞处理机制](#tcp-congestion-handling-mechanisms-tcp-拥塞处理机制)
    - [Slow Start / 慢启动](#slow-start-慢启动)
    - [Congestion Avoidance / 拥塞避免](#congestion-avoidance-拥塞避免)
    - [Fast Retransmit / 快重传](#fast-retransmit-快重传)
    - [Fast Recovery / 快恢复](#fast-recovery-快恢复)

### List of Figures / 插图目录

- Figure 43-1: Process multiplexing and demultiplexing in TCP/IP. In a typical machine that is running TCP/IP, there are many different protocols and applications running simultaneously. This example shows four different applications communicating between a client and server machine. All four are multiplexed for transmission using the same IP software and physical connection; received data is demultiplexed and passed to the appropriate application. IP, TCP, and UDP provide a way of keeping the data from each application distinct. / 图 43-1：TCP/IP 中的进程复用与解复用。在一台运行 TCP/IP 的典型机器中，同时运行着许多不同的协议和应用程序。该示例展示了四个不同的应用程序在客户机和服务器之间进行通信。这四个应用的数据全部通过相同的 IP 软件和物理连接进行复用传输；接收到的数据则被解复用并传递给对应的应用程序。IP、TCP 和 UDP 提供了一种保持各应用数据彼此区分开来的机制。
- Figure 43-2: TCP/IP process multiplexing/demultiplexing using TCP/UDP ports. A more concrete version of Figure 43-1, this figure shows how TCP and UDP ports accomplish software multiplexing and demultiplexing. Again there are four different TCP/IP applications communicating, but this time I am showing only the traffic going from the client to the server. Two of the applications use TCP, and two use UDP. Each application on the client sends messages using a specific TCP or UDP port number. The server’s UDP or TCP software uses these port numbers to pass the datagrams to the appropriate application process. / 图 43-2：使用 TCP/UDP 端口实现的 TCP/IP 进程复用/解复用。作为图 43-1 的更具体版本，该图展示了 TCP 和 UDP 端口如何完成软件层面的复用与解复用。图中同样有四个不同的 TCP/IP 应用程序在进行通信，但这次仅展示从客户端到服务器的流量。其中两个应用使用 TCP，另外两个使用 UDP。客户端上的每个应用都使用特定的 TCP 或 UDP 端口号发送消息，服务器上的 UDP 或 TCP 软件则根据这些端口号将数据报传递给相应的应用进程。
- Figure 43-3: TCP/IP client/server application port mechanics. This highly simplified example shows how clients and servers use port numbers for a request/reply exchange. The client is making an HTTP request and sends it to the server at HTTP’s well-known port number, 80. Its port number for this exchange is the pseudo-randomly selected port 3022 from the request. / 图 43-3：TCP/IP 客户端/服务器应用端口工作机制。这个高度简化的示例展示了客户端和服务器如何在请求/回复交换中使用端口号。客户端发起 HTTP 请求并将其发送到服务器上 HTTP 的熟知端口号 80，而在此次交换中客户端自身使用的端口号是从请求中伪随机选出的端口 3022。
- Figure 44-1: UDP message format / 图 44-1：UDP 消息格式
- Figure 44-2: UDP pseudo header format / 图 44-2：UDP 伪首部格式
- Figure 46-1: TCP data stream processing and segment packaging — TCP is different from most protocols because it does not require applications that use it to send data to it in messages. Once a TCP connection is set up, an application protocol can send TCP a steady stream of bytes that does not need to conform to any particular structure. TCP packages these bytes into segments that are sized based on a number of different parameters. These segments are passed to IP, where they are encapsulated into IP datagrams and transmitted. The receiving device reverses the process: Segments are removed from IP datagrams, and then the bytes are taken from the segments and passed up to the appropriate recipient application protocol as a byte stream. / 图 46-1：TCP 数据流处理与报文段封装——TCP 与大多数协议不同，它不要求上层应用以报文形式向其发送数据。一旦建立 TCP 连接，应用协议就可以向 TCP 发送连续的字节流，而无需符合任何特定结构。TCP 根据若干参数确定大小，将这些字节打包成报文段。这些报文段被传递给 IP，封装成 IP 数据报后进行传输。接收设备则执行相反的过程：从 IP 数据报中取出报文段，再从报文段中提取字节，并以字节流的形式向上传递给相应的接收端应用协议。
- Figure 46-2: Operation of an unreliable protocol — In a system such as the one that IP uses, if a message gets to its destination, that’s great; otherwise, nobody will have a clue. Some external mechanism is needed to take care of the lost message, unless the protocol doesn’t really care whether a few bits and pieces are missing from its message stream. / 图 46-2：不可靠协议的运行方式——在 IP 所使用的这种系统中，如果报文到达了目的地，那当然很好；否则，谁都不会知道它丢了。除非协议根本不在乎报文流中少了几个零碎数据，否则就需要某种外部机制来处理丢失的报文。
- Figure 46-3: Basic reliability: positive acknowledgment with retransmission (PAR) — This diagram shows one of the most common and simple techniques for ensuring reliability. Each time Device A sends a message, it starts a timer. Device B sends an acknowledgment back to Device A when it receives a message, so that Device A knows that it successfully transmitted the message. If a message is lost, the timer goes off, and Device A retransmits the data. Note that only one message can be outstanding at any time, making this system rather slow. / 图 46-3：基本可靠性：带重传的肯定确认（PAR）——此图展示了确保可靠性的最常见、最简单的技术之一。每当设备 A 发送一条报文时，都会启动一个计时器。设备 B 收到报文后会向设备 A 发回确认，使设备 A 知道传输成功。如果报文丢失，计时器超时，设备 A 便重传数据。请注意，在任意时刻只能有一条未确认的报文，这使得该系统相当缓慢。
- Figure 46-4: Enhanced PAR — This diagram shows two enhancements to the basic PAR scheme from Figure 46-3. First, each message now has an identification number; each can be acknowledged individually, so more than one message can be in transit at a given time. Second, Device B regularly communicates to Device A a send limit parameter, which restricts the number of messages Device A can have outstanding at once. Device B can adjust this parameter to control the flow of data from Device A. / 图 46-4：增强型 PAR——此图展示了对图 46-3 中基本 PAR 方案的两项增强。第一，每条报文现在都有一个标识号，每条报文都可以单独确认，因此同一时刻可以有多条报文在传输途中。第二，设备 B 定期向设备 A 通知一个“发送上限”参数，用于限制设备 A 同时可以拥有的未确认报文数量。设备 B 可以调整该参数来控制来自设备 A 的数据流量。
- Figure 46-5: Conceptual division of TCP transmission stream into categories / 图 46-5：TCP 发送流的概念性分类
- Figure 46-6: TCP transmission stream categories and send window terminology — This diagram shows the same categories as the ones in Figure 46-5, except that it shows the send window as well. The black box is the overall send window (categories 2 and 3 combined); the light gray box represents the bytes already sent (category 2), and the dark gray box is the usable window (category 3). / 图 46-6：TCP 发送流类别与发送窗口术语——此图展示了与图 46-5 相同的类别，只是额外标出了发送窗口。黑框代表整体发送窗口（类别 2 与类别 3 之和）；浅灰框代表已发送的字节（类别 2）；深灰框则是可用窗口（类别 3）。
- Figure 46-7: TCP stream categories and window after sending usable window bytes — This diagram shows the result of the device sending all the bytes that it is allowed to transmit in its usable window. It is the same as Figure 46-6, except that all the bytes in category 3 have moved to category 2. The usable window is now zero and will remain so until it receives an acknowledgment for bytes in category 2. / 图 46-7：发送可用窗口中的字节后的 TCP 流类别与窗口——此图展示了设备将其可用窗口中所有允许传输的字节全部发出后的结果。它与图 46-6 相同，只是类别 3 中的所有字节都已移入类别 2。此时可用窗口变为零，并且会一直保持为零，直到收到对类别 2 中字节的确认。
- Figure 46-8: Sliding the TCP send window — After receiving acknowledgment for bytes 32 to 36, the bytes move from category 2 to 1 (shown in dark shading). The send window shown in Figure 46-7 slides right by 5 bytes; shifting 5 bytes from category 4 to 3, and opening a new usable window. / 图 46-8：滑动 TCP 发送窗口——收到对第 32 至 36 字节的确认后，这些字节从类别 2 移入类别 1（图中以深色阴影表示）。图 46-7 中的发送窗口向右滑动 5 个字节，将 5 个字节从类别 4 移入类别 3，从而打开了一个新的可用窗口。
- Figure 47-1: The TCP finite state machine (FSM) This diagram illustrates the simplified TCP FSM. The shadings are not an official part of the definition of the FSM; I have added them to show more clearly the sequences the two devices took to open and close a link. For establishment and termination, there is a regular sequence, in which the initiating and responding devices go through different states, and a simultaneous sequence, in which each uses the same sequence. / 图 47-1：TCP 有限状态机（FSM）。该图展示了简化的 TCP FSM。图中的阴影并非 FSM 正式定义的一部分，是我为了更清楚地显示两台设备在打开和关闭链路时所遵循的序列而添加的。对于连接的建立与终止，既有发起方与响应方经历不同状态的常规序列，也有双方使用相同序列的同时操作序列。
- Figure 47-2: TCP three-way handshake connection establishment procedure This diagram illustrates how a client and server establish a conventional connection. It shows how the three messages sent during the process and how each device transitions from the CLOSED state through intermediate states until the session is in the ESTABLISHED state. / 图 47-2：TCP 三次握手连接建立过程。该图展示了客户机与服务器如何建立常规连接，显示了该过程中发送的三条消息，以及每台设备如何从 CLOSED 状态经由中间状态转换到 ESTABLISHED 状态。
- Figure 47-3: TCP simultaneous open connection establishment procedure This diagram shows what happens when two devices try to open a connection to each other at the same time. In this case, instead of a three-way handshake, each sends a SYN and receives an ACK. They each follow the same sequence of states, which differs from both sequences in the normal three-way handshake. / 图 47-3：TCP 同时打开连接建立过程。该图展示了当两台设备同时尝试向对方打开连接时会发生什么情况。在这种情况下，不存在三次握手，而是双方各自发送一个 SYN 并接收一个 ACK。它们遵循完全相同的状态序列，这一序列与常规三次握手中的任意一方序列都不同。
- Figure 47-4: TCP sequence number synchronization — This diagram illustrates the same three-way handshake connection establishment procedure that I introduced in Figure 47-2, except this time I have shown the Sequence Number and Acknowledgment Number fields in each message, so that you can see how each of the two devices use them to establish initial sequence numbers for data exchange. / 图 47-4：TCP 序列号同步——该图展示了与图 47-2 中相同的三次握手连接建立过程，不同之处在于图中标出了每个报文中的“序列号”和“确认号”字段，以便你了解两台设备如何使用它们为数据交换确立初始序列号。
- Figure 47-5: TCP connection termination procedure — This diagram shows the conventional termination procedure for a TCP session, with one device initiating termination and the other responding. In this case, the client initiates; it sends a FIN, which the server acknowledges. The server waits for the server process to be ready to close and then sends its FIN, which the client acknowledges. The client waits for a period of time in order to ensure that the device receives its ACK, before proceeding to the CLOSED state. / 图 47-5：TCP 连接终止过程——该图展示了 TCP 会话的常规终止过程，由一台设备发起终止，另一台设备进行响应。在此例中，由客户端发起；它发送一个 FIN，服务器对其进行确认。服务器等待其服务进程准备好关闭后，再发送自己的 FIN，客户端对其进行确认。客户端在进入 CLOSED 状态之前会等待一段时间，以确保对方收到了自己的 ACK。
- Figure 47-6: TCP simultaneous connection termination procedure — Under certain circumstances, both devices may decide to terminate a connection simultaneously, or nearly simultaneously. In this case, each sends a FIN and, before getting an ACK for it, receives the other device’s FIN. Each acknowledges the other’s FIN and waits for a period of time before closing the connection. Note the transition through the CLOSING state, which is used only as part of simultaneous termination. / 图 47-6：TCP 同时连接终止过程——在某些情况下，两台设备可能会同时或几乎同时决定终止连接。此时，双方各自发送一个 FIN，并在收到对应的 ACK 之前收到了对方的 FIN。双方各自确认对方的 FIN，并在关闭连接前等待一段时间。请注意图中经过 CLOSING 状态的转换，该状态仅在同时终止连接时使用。
- Figure 48-1: TCP segment format / 图 48-1：TCP 报文段格式
- Figure 48-2: TCP pseudo header for checksum calculation / 图 48-2：用于校验和计算的 TCP 伪首部
- Figure 48-3: TCP header checksum calculation. To calculate the TCP segment header’s Checksum field, the TCP pseudo header is first constructed and placed, logically, before the TCP segment. The checksum is then calculated over both the pseudo header and the TCP segment. The pseudo header is then discarded. / 图 48-3：TCP 首部校验和计算。为计算 TCP 报文段首部的 Checksum 字段，首先构建 TCP 伪首部并在逻辑上将其置于 TCP 报文段之前，然后对伪首部和 TCP 报文段一起计算校验和，最后将伪首部丢弃。
- Figure 48-4: TCP transmission categories, send window, and pointers. This diagram is the same as Figure 46-6 (in Chapter 46), but shows the TCP send pointers. SND.UNA points to the start of Transmit Category 2, SND.NXT points to the start of Transmit Category 3, and SND.WND is the size of the send window. The size of the usable window (the hatched rectangle) can be calculated as shown from those three pointers. / 图 48-4：TCP 发送类别、发送窗口与指针。此图与第 46 章中的图 46-6 相同，但展示了 TCP 发送指针。SND.UNA 指向发送类别 2 的开始，SND.NXT 指向发送类别 3 的开始，SND.WND 是发送窗口的大小。可用窗口（阴影矩形）的大小可以如上图所示通过这三个指针计算得出。
- Figure 48-5: TCP receive categories and pointers. This diagram is the complement of Figure 48-4, showing how the categories are set up for the receiving device. Categories 1 and 2 have been combined since there is no differentiation between “received and unacknowledged” and “received and acknowledged.” This example shows the state of the receiving device prior to receipt of the 14 bytes that in Figure 48-4 have already been sent. / 图 48-5：TCP 接收类别与指针。此图与图 48-4 互补，展示了接收设备的类别设置方式。由于不需要区分“已接收但未确认”和“已接收并已确认”，类别 1 和类别 2 已合并。此例展示了接收设备在收到图 48-4 中已发出的那 14 个字节之前的状态。
- Figure 48-6: TCP transaction example showing the server’s send pointers. The transaction of Table 48-6 from the perspective of the server. See Figure 48-7 for the client’s pointers. / 图 48-6：展示服务器发送指针的 TCP 事务示例。从服务器视角呈现表 48-6 中的事务过程。客户端指针请参见图 48-7。
- Figure 48-7: TCP transaction example showing client’s send pointers. The transaction of Table 48-6 from the perspective of the client. See Figure 48-6 for the server’s pointers. / 图 48-7：展示客户端发送指针的 TCP 事务示例。从客户端视角呈现表 48-6 中的事务过程。服务器指针请参见图 48-6。
- Figure 49-1: TCP transaction example with retransmission / 图 49-1：带有重传的 TCP 传输示例
- Figure 49-2: TCP aggressive retransmission example / 图 49-2：TCP 激进重传示例
- Figure 49-3: TCP retransmission with selective acknowledgment (SACK) / 图 49-3：使用选择性确认（SACK）的 TCP 重传
- Figure 49-4: TCP window size adjustments and flow control This diagram shows three message cycles, each of which results in the server reducing its receive window. In the first cycle, the server reduces it from 360 to 260 bytes, so the client’s usable window can increase by only 40 bytes when it gets the server’s acknowledgment. In the second and third cycles, the server reduces the window size by the amount of data it receives, which temporarily freezes the client’s send window size, halting it from sending new data. / 图 49-4：TCP 窗口大小调整与流量控制 该图展示了三个报文周期，每个周期都会导致服务器减小其接收窗口。在第一个周期中，服务器将窗口从 360 字节减小到 260 字节，因此客户端收到服务器确认后，其可用窗口仅能增加 40 字节。在第二个和第三个周期中，服务器按其收到的数据量等额减小窗口大小，这暂时冻结了客户端的发送窗口大小，阻止其发送新数据。
- Figure 49-5: The problem with shrinking the TCP window In this modification of the example of Figure 49-4, the client begins with a usable window size of 360 bytes. It sends a 140-byte segment and then a short time thereafter sends one of 180 bytes. The server is busy, however, and when it receives the first transmission, it decides to reduce its buffer to 240 bytes. It holds the 140 bytes just received and reduces its receive window all the way down to 100 bytes. When the client’s 180-byte segment arrives, there is room for only 100 of the 180 bytes in the server’s buffer. When the client gets the new window size advertisement of 100, it will have a problem, because it already has 180 bytes sent but not acknowledged. / 图 49-5：收缩 TCP 窗口引发的问题 在对图 49-4 示例的这一修改版中，客户端以 360 字节的可用窗口大小开始。它发送了一个 140 字节的报文段，不久后又发送了一个 180 字节的报文段。然而，服务器正忙，当它收到第一次传输时，决定将其缓冲区减小到 240 字节。它保留了刚收到的 140 字节，并将接收窗口一路减小到 100 字节。当客户端的 180 字节报文段到达时，服务器缓冲区中只有足够容纳其中 100 字节的空间。当客户端收到值为 100 的新窗口大小通告时，就会遇到麻烦，因为它已经有 180 字节处于已发送但未确认的状态。
- Figure 49-6: TCP silly window syndrome (SWS) This diagram shows one example of how the phenomenon known as TCP silly window syndrome can arise. The client is trying to send data as fast as possible to the server, which is very busy and cannot clear its buffers promptly. Each time the client sends data, the server reduces its receive window. The size of the messages the client sends shrinks until it is sending only very small, inefficient segments. Note that in this diagram, I have shown the server’s buffer fixed in position, rather than sliding to the right, as in the other diagrams in this chapter. This way, you can see the receive window decreasing in size more easily. / 图 49-6：TCP 糊涂窗口综合征（SWS） 该图展示了 TCP 糊涂窗口综合征如何产生的一个示例。客户端试图尽可能快地向服务器发送数据，而服务器非常繁忙，无法及时清空缓冲区。客户端每次发送数据，服务器都会减小其接收窗口。客户端发送的报文大小不断缩小，直到最后只发送非常小且低效的报文段。请注意，在此图中我将服务器的缓冲区位置固定了下来，而不是像本章其他图那样向右滑动。这样你就能更容易地看出接收窗口在不断变小。

---
# Part II-8: TCP/IP Transport Layer Protocols / 第 II-8 部分：TCP/IP 传输层协议

The first three layers of the OSI Reference Model—the physical layer, data link layer, and network layer—are very important layers for understanding how networks function. The physical layer moves bits over wires; the data link layer moves frames on a network; and the network layer moves datagrams on an internetwork. Taken as a whole, they are the parts of a protocol stack that are responsible for the actual nuts and bolts of getting data from one place to another.

OSI 参考模型的前三层——物理层、数据链路层和网络层——是理解网络如何运行的关键层级。物理层在线路上传输比特，数据链路层在网络上传输帧，网络层则在互联网络上传输数据报。从整体上看，它们是协议栈中负责把数据从一个地方实际送到另一个地方的核心基础部分。

Immediately above these three layers is the fourth layer of the OSI Reference Model: the transport layer, called the host-to-host transport layer in the TCP/IP model. This layer is interesting in that it resides in the very architectural center of the model. Accordingly, it represents an important transition point between the hardware-associated layers below it that do the grunt work and the layers above that are more software-oriented and abstract.

紧接在这三层之上的是 OSI 参考模型的第四层：传输层（在 TCP/IP 模型中称为主机到主机传输层）。有趣的是，该层恰好位于整个模型的架构中心。因此，它代表了一个重要的过渡点：下方是与硬件紧密相关、承担底层苦力工作的层级，上方则是更加面向软件、更加抽象的层级。

Protocols running at the transport layer are charged with providing several important services to enable software applications in higher layers to work over an internetwork. They are typically responsible for allowing connections to be established and maintained between software services on possibly distant machines. Many higher-layer applications need to send data in a reliable way, without needing to worry about error correction, lost data, or flow management. However, network layer protocols are typically unreliable and unacknowledged. Transport layer protocols are often very tightly tied to the network layer protocols directly below them and designed specifically to take care of functions that are not dealt with by those protocols.

运行在传输层的协议肩负着提供多项重要服务的职责，以便高层软件应用程序能够在互联网络上正常工作。它们通常负责在可能相距遥远的计算机上的软件服务之间建立并维护连接。许多高层应用程序需要以可靠的方式发送数据，而无需担心纠错、数据丢失或流量管理。然而，网络层协议通常是不可靠且无确认机制的。因此，传输层协议往往与其正下方的网络层协议紧密绑定，并专门设计用于处理那些网络层协议未能解决的功能。

This part describes transport layer protocols and related technologies used in the TCP/IP protocol suite. There are two main protocols at this layer: the Transmission Control Protocol (TCP) and the User Datagram Protocol (UDP). UDP is the simpler of the two and doesn’t take a great deal of time to explain. In contrast, TCP is a rather complex protocol that is also a very important part of the TCP/IP protocol suite, and thus it requires considerably more explanation.

本部分介绍 TCP/IP 协议族中使用的传输层协议及相关技术。该层有两个主要协议：传输控制协议（TCP）和用户数据报协议（UDP）。UDP 是两者中较简单的一个，不需要花费太多篇幅来讲解。相比之下，TCP 是一个相当复杂的协议，同时也是 TCP/IP 协议族中极其重要的组成部分，因此需要多得多的篇幅进行阐述。

The first chapter in this part provides a quick overview of the roles of these two protocols in the TCP/IP protocol suite, a discussion of why they are both important, and a summary that compares their key attributes. The second chapter describes the method that both protocols employ for addressing, using transport layer ports and sockets. The third chapter contains a discussion of UDP.

本部分的第一章简要概述这两种协议在 TCP/IP 协议族中的作用，讨论为什么它们都至关重要，并对它们的关键属性进行对比总结。第二章介绍这两种协议用于寻址的方法，即使用传输层端口和套接字。第三章则对 UDP 进行专门讨论。

The remaining five chapters encompass a comprehensive description of the concepts, characteristics, and functions of TCP. The fourth chapter in this part provides an overview of TCP, describing its history, what it does, and how it works. The fifth chapter covers some important background information that is necessary to understanding how TCP operates, explaining key concepts such as streams and segments, sliding windows, and TCP ports and connections. The sixth chapter describes the process used by TCP to establish, maintain, and terminate sessions. The seventh chapter describes TCP messages and how they are formatted and transferred. Finally, the last chapter in this part shows how TCP provides reliability and other important transport layer functions, such as flow control, retransmission of lost data, and congestion avoidance.

其余五章全面描述了 TCP 的概念、特性与功能。本部分的第四章概述 TCP，介绍其历史、功能及工作原理。第五章涵盖理解 TCP 运行机制所必需的一些重要背景知识，解释流与报文段、滑动窗口以及 TCP 端口和连接等关键概念。第六章描述 TCP 用于建立、维护和终止会话的过程。第七章介绍 TCP 消息及其格式化与传输方式。最后，本部分的最后一章展示 TCP 如何提供可靠性及其他重要的传输层功能，例如流量控制、丢失数据重传和拥塞避免。

Since TCP is built on top of the Internet Protocol (IP), in describing TCP, I assume that you have at least a basic familiarity with IP (covered in Part II-3; specifically, see Chapters 15 and 16 for descriptions of basic IP concepts).

由于 TCP 构建在网际协议（IP）之上，在讲解 TCP 时，我假定你至少对 IP 有基本的了解（相关内容见第 II-3 部分；具体可参阅第 15 章和第 16 章关于 IP 基本概念的介绍）。

# Chapter 42: Overview and Comparison of TCP and UDP / 第 42 章：TCP 与 UDP 概述及比较

TCP/IP is the most important internetworking protocol suite in the world. It is the basis for the Internet and the “language” spoken by the vast majority of the world’s networked computers. TCP/IP includes a large set of protocols that operate at the network layer and the layers above it. The suite as a whole is anchored at layer 3 by the Internet Protocol (IP), which many people consider the single most important protocol in the world of networking.

TCP/IP 是世界上最重要的互联网络协议族。它是互联网的基础，也是全球绝大多数联网计算机所通用的“语言”。TCP/IP 包含大量运行在网络层及其以上各层的协议。整个协议族在第 3 层以网际协议（IP）为核心支柱，许多人认为 IP 是网络世界中最重要的单一协议。

Of course, there’s a bit of architectural distance between the network layer and the applications that run at the layers well above that layer. IP is the protocol that performs the bulk of the functions needed to make an internetwork work, but it does not include some capabilities that many applications need. In TCP/IP, a pair of protocols that operate at the transport layer performs these tasks. The protocols are the Transmission Control Protocol (TCP) and the User Datagram Protocol (UDP).

当然，网络层与运行在其上方高层的应用程序之间还存在一定的架构距离。IP 完成了使互联网络正常运转所需的大部分功能，但它并未包含许多应用程序所需要的一些能力。在 TCP/IP 中，这些任务由运行在传输层的一对协议来完成，它们就是传输控制协议（TCP）和用户数据报协议（UDP）。

Of these two, TCP gets the most attention. It is the transport layer protocol that is most often associated with TCP/IP. It is also the transport protocol that many of the Internet’s most popular applications use.

在这两者中，TCP 受到的关注最多。它是人们提到 TCP/IP 时最常联想到的传输层协议，也是互联网上许多最受欢迎的应用程序所使用的传输协议。

UDP, on the other hand, gets second billing. However, UDP and TCP are really peers that play the same role in TCP/IP. They function very differently and provide different benefits for and drawbacks to the applications that use them. Yet they are both important to the protocol suite as a whole. This chapter introduces what TCP and UDP do and highlights the similarities and differences between them.

另一方面，UDP 往往居于次席。然而，UDP 与 TCP 实际上是对等的协议，在 TCP/IP 中扮演着相同的角色。它们的运行方式截然不同，为使用它们的应用程序带来了不同的优点与缺点，但两者对于整个协议族而言都同样重要。本章将介绍 TCP 和 UDP 的作用，并重点说明它们之间的异同。

## Two Protocols for TCP/IP Transport Layer Requirements / 满足 TCP/IP 传输层需求的两种协议

The transport layer in a protocol suite is responsible for a specific set of functions. For this reason, you might expect that the TCP/IP suite would have a single main transport protocol that performs those functions, just as it has IP as its core protocol at the network layer. But there are two different widely used TCP/IP transport layer protocols, an arrangement that is probably one of the best examples of the power of protocol layering (showing that it was worth all the time you spent learning to understand that pesky OSI Reference Model back in Chapters 5 through 7).

协议族中的传输层负责一组特定的功能。因此，你可能会以为 TCP/IP 协议族会像在网络层以 IP 作为核心协议一样，在传输层也只设有一个主传输协议来履行这些职能。然而，TCP/IP 实际上有两种广泛使用的不同传输层协议，这种安排或许正是协议分层威力的最佳例证之一（这也说明你当初在第 5 章到第 7 章花时间学习那个令人头疼的 OSI 参考模型是完全值得的）。

Let’s start with a look back at layer 3. In my overview of the key operating characteristics of IP in Chapter 15, I described several limitations of IP. The most important limitations are that IP is connectionless, unreliable, and unacknowledged. Using a best-effort paradigm, data is sent over an IP internetwork without first establishing a connection. Messages usually get where they need to go, but there are no guarantees, and the sender usually doesn’t even know if the data arrived at its destination.

让我们先回顾一下第 3 层。在第 15 章概述 IP 的关键运行特性时，我描述了 IP 的几项局限性。其中最重要的局限在于 IP 是无连接、不可靠且无确认机制的。采用“尽力而为”（best-effort）的范式，数据在通过 IP 互联网络发送之前不会先建立连接。消息通常能够到达目的地，但没有任何保证，而且发送方通常甚至不知道数据是否已经抵达目的地。

These characteristics present serious problems for software. Many, if not most, applications need to be able to count on the fact that the data they send will get to its destination without loss or error. Applications also want the connection between two devices to be automatically managed, with problems such as congestion and flow control taken care of as needed. Unless some mechanism is provided for this at lower layers, every application would need to perform these jobs, and that would be a massive duplication of effort.

这些特性给软件带来了严重的问题。许多（即便不是绝大多数）应用程序都需要确信自己发送的数据能够无丢失、无差错地到达目的地。应用程序还希望两台设备之间的连接能够得到自动管理，并在需要时妥善处理拥塞和流量控制等问题。除非底层提供了相应的机制，否则每个应用程序都必须自行完成这些工作，这将造成巨大的重复劳动。

In fact, you might argue that establishing connections, providing reliability, and handling retransmissions, buffering, and data flow are sufficiently important that it might have been best to simply build these abilities directly into IP. Interestingly, that was exactly the case in the early days of TCP/IP. In the beginning there was just a single protocol called TCP. It combined the tasks of IP with the reliability and session management features that I just mentioned. There’s a big problem with this, however: Establishing connections, providing a mechanism for reliability, managing flow control, managing acknowledgments, and managing retransmissions all come at a cost of time and bandwidth. Building all of these capabilities into a single protocol that spanned layers 3 and 4 would mean that all applications would receive the benefits of reliability, but would also take on the costs. While this approach would be fine for many applications, there are others that either don’t need the reliability or can’t afford the overhead required to provide it.

事实上，你可能会认为建立连接、提供可靠性以及处理重传、缓冲和数据流这些功能如此重要，或许最好直接将它们内置到 IP 中。有趣的是，在 TCP/IP 的早期阶段情况恰恰如此。最初只有一个名为 TCP 的单一协议，它将 IP 的任务与刚才提到的可靠性和会话管理特性结合在了一起。然而，这样做存在一个很大的问题：建立连接、提供可靠性机制、管理流量控制、管理确认和管理重传都需要付出时间和带宽上的代价。如果将所有这些能力构建到一个横跨第 3 层和第 4 层的单一协议中，就意味着所有应用程序虽然都能享受到可靠性的好处，但也必须承担相应的开销。对于许多应用程序来说这种做法固然不错，但还有另一些应用程序要么不需要可靠性，要么无法承受提供可靠性所需的开销。

The solution was simple: Let the network layer (IP) take care of basic data movement on the internetwork, and define two protocols at the transport layer. One protocol would provide a rich set of services for applications that need that functionality, and the understanding would be that some overhead would be required when using this protocol. The other protocol would be simpler, providing little in the way of classic layer 4 functions, but it would be fast and easy to use.

解决方法很简单：让网络层（IP）负责互联网络上最基本的数据传输，同时在传输层定义两个协议。其中一个协议为需要相应功能的应用程序提供一套丰富的服务，前提是使用该协议需要承担一定的开销；另一个协议则更为简单，几乎不提供传统的第 4 层功能，但它速度快且易于使用。

Thus, the result was two TCP/IP transport layer protocols:

因此，最终形成了以下两种 TCP/IP 传输层协议：

- **Transmission Control Protocol (TCP):** TCP is a full-featured, connection-oriented, reliable transport protocol for TCP/IP applications. It provides transport layer addressing that allows multiple software applications to simultaneously use a single IP address, and it allows a pair of devices to establish a virtual connection and then pass data bidirectionally. Transmissions are managed using a special sliding window system, with unacknowledged transmissions detected and automatically retransmitted. Additional functionality allows the flow of data between devices to be managed, and special circumstances to be addressed.

- **传输控制协议（TCP）：** TCP 是面向 TCP/IP 应用程序的功能齐全、面向连接且可靠的传输协议。它提供传输层寻址，允许多个软件应用程序同时使用同一个 IP 地址，并使一对设备能够建立虚拟连接，进而双向传输数据。传输过程使用专门的滑动窗口系统进行管理，未收到确认的传输会被检测出来并自动重传。此外，它还提供额外功能，用于管理设备之间的数据流以及处理各种特殊情况。

- **User Datagram Protocol (UDP):** In contrast, UDP is a very simple transport protocol that provides transport layer addressing like TCP, but little else. UDP is barely more than a wrapper protocol that provides a way for applications to access IP. No connection is established, transmissions are unreliable, and data can be lost.

- **用户数据报协议（UDP）：** 相比之下，UDP 是一个非常简单的传输协议，它像 TCP 一样提供传输层寻址，除此之外几乎不提供其他功能。UDP 充其量只是一个封装协议，为应用程序提供访问 IP 的途径。它不建立连接，传输是不可靠的，数据也可能会丢失。

> **[Key Concept / 核心概念]** Many TCP/IP applications require different transport requirements, thus two TCP/IP transport layer protocols are necessary. The Transmission Control Protocol (TCP) is a full-featured, connection-oriented protocol that provides the acknowledged delivery of data while managing traffic flow and handling issues such as congestion and transmission loss. The User Datagram Protocol (UDP), in contrast, is a much simpler protocol that concentrates only on delivering data in order to maximize the speed of communication when the features of TCP are not required.
>
> 许多 TCP/IP 应用程序具有不同的传输需求，因此需要两种 TCP/IP 传输层协议。传输控制协议（TCP）是一种功能齐全、面向连接的协议，它提供带确认的数据交付，同时管理数据流量并处理拥塞和传输丢失等问题。相比之下，用户数据报协议（UDP）是一种简单得多的协议，在不需要 TCP 各种特性时，它只专注于交付数据以最大限度地提高通信速度。

## Applications of TCP and UDP / TCP 与 UDP 的应用

To use an analogy, TCP is a fully loaded luxury performance sedan with a chauffeur and a satellite tracking/navigation system. It provides a lot of frills, comfort, and performance. It virtually guarantees that you will get where you need to go without any problems, and any concerns that do arise can be corrected. In contrast, UDP is a stripped-down race car. Its goal is simplicity and speed; everything else is secondary. You will probably get where you need to go, but you can have trouble keeping race cars up and running.

打个比方，TCP 就像一辆配置齐全、配有专属司机和卫星跟踪导航系统的豪华高性能轿车。它提供丰富的附加功能、舒适性和出色性能，几乎可以保证你毫无问题地抵达目的地，即便途中出现任何状况也能得到妥善纠正。相比之下，UDP 则像一辆精简到极致的赛车。它的目标是简单和速度，其余一切都是次要的。你大概也能到达目的地，但要想让赛车始终保持正常运转可能会有点麻烦。

Having two transport layer protocols with such complementary strengths and weaknesses provides considerable flexibility to the creators of networking software.

拥有两种优缺点如此互补的传输层协议，为网络软件开发者提供了极大的灵活性。

### TCP Applications / TCP 应用

Most typical applications need the reliability and other services provided by TCP, and most applications don’t care about the loss of a small amount of performance due to TCP’s overhead requirements. For example, most applications that transfer files or important data between machines use TCP, because the loss of any portion of the file renders the data useless. Examples include such well-known applications as the Hypertext Transfer Protocol (HTTP), which is used by the World Wide Web (WWW), the File Transfer Protocol (FTP), and the Simple Mail Transfer Protocol (SMTP). I describe TCP applications in more detail in Section III.

大多数典型应用程序都需要 TCP 提供的可靠性及其他服务，而且大多不在意因 TCP 开销而损失的少量性能。例如，大多数在计算机之间传输文件或重要数据的应用程序都使用 TCP，因为文件丢失任何一部分都会导致数据毫无用处。典型例子包括众所周知的超文本传输协议（HTTP，用于万维网 WWW）、文件传输协议（FTP）以及简单邮件传输协议（SMTP）。我将在第 III 部分更详细地介绍 TCP 应用程序。

### UDP Applications / UDP 应用

What sort of application doesn’t care if its data gets there, and why would anyone want to use such an unreliable application? You might be surprised. A lot of TCP/IP protocols use UDP. It is a good match when the application doesn’t really care if some of the data gets lost, such as if you are streaming video or multimedia. The application won’t notice one lost byte of data. UDP is also a good match when the application itself chooses to provide some other mechanism to make up for the lack of functionality in UDP.

究竟什么样的应用程序不在乎自己的数据是否能送达？又为什么会有人愿意使用如此不可靠的协议呢？你可能会感到惊讶，其实有很多 TCP/IP 协议都在使用 UDP。当应用程序并不真正在意少量数据丢失时（例如流媒体视频或多媒体传输），UDP 非常适合——应用程序根本察觉不到丢失的一个字节。当应用程序自身选择提供其他机制来弥补 UDP 功能的不足时，UDP 同样是一个很好的选择。

Applications that send very small amounts of data often use UDP and assume that the client will just send a new request later on if a request is sent and a reply is not received. This provides enough reliability without the overhead of a TCP connection. I discuss some common UDP applications in Chapter 44.

发送极少量数据的应用程序也经常使用 UDP，它们通常假定如果发出了请求但未收到回复，客户端稍后重新发送一次新请求即可。这样既能提供足够的可靠性，又避免了建立 TCP 连接的开销。我将在第 44 章讨论一些常见的 UDP 应用程序。

> **[Key Concept / 核心概念]** Most typical applications, especially ones that send files or messages, require that data be delivered reliably, and therefore use TCP for transport. The loss of a small amount of data usually is not a concern to applications that use UDP or that use their own application-specific procedures for dealing with potential delivery problems.
>
> 大多数典型应用程序（尤其是发送文件或消息的应用程序）都要求数据能够可靠交付，因此使用 TCP 进行传输。而使用 UDP 的应用程序通常并不担心丢失少量数据，或者会使用自身针对应用定制的过程来处理潜在的交付问题。

Note that even though TCP is often described as being slower than UDP, this is a relative measurement. TCP is a very well-written protocol that is capable of highly efficient data transfers. It is slow only compared to UDP because of the overhead of establishing and managing connections. The difference can be significant, but it is not enormous.

请注意，尽管人们常说 TCP 比 UDP 慢，但这只是一个相对的衡量。TCP 是一个设计非常精良的协议，能够实现极其高效的数据传输。它只是由于建立和管理连接所带来的开销，在与 UDP 相比时才显得慢一些。这种差异可能比较明显，但绝非巨大。

Incidentally, if you want a good real-world illustration of why it’s valuable to have both UDP and TCP, consider message transport under the Domain Name System (DNS). As described in Chapter 57, DNS actually uses UDP for certain types of communication and TCP for others.

顺便一提，如果你想找一个现实世界中很好的例子来说明同时拥有 UDP 和 TCP 为何如此有价值，不妨看看域名系统（DNS）的消息传输机制。正如第 57 章所述，DNS 实际上在某些类型的通信中使用 UDP，而在另一些类型中使用 TCP。

## Summary Comparison of UDP and TCP / UDP 与 TCP 对比总结

In the next few chapters, we will explore both UDP and TCP in further detail. I will help you to understand much better the strengths and drawbacks of both protocols. While informative, these chapters are time-consuming to read. Thus, for your convenience, I have included Table 42-1, which describes the most important attributes of both protocols and how they contrast with each other.

在接下来的几章中，我们将更深入地探讨 UDP 和 TCP，帮助你更好地理解这两种协议的优势与不足。虽然这些章节内容详实，但阅读起来比较耗时。因此，为了方便查阅，我附上了表 42-1，其中列出了这两种协议最重要的属性及其相互之间的对比。

![Table 42-1](images/table_42_1.png)

# Chapter 43: TCP and UDP Addressing: Ports and Sockets / 第 43 章：TCP 与 UDP 寻址：端口与套接字

Internet Protocol (IP) addresses are the main form of addressing used on a TCP/IP network. These network layer addresses uniquely identify each network interface, and as such, they serve as the mechanism by which data is routed to the correct network on the internetwork and then to the correct device on that network.

网际协议（IP）地址是 TCP/IP 网络中使用的主要寻址形式。这些网络层地址唯一地标识每个网络接口，从而充当将数据路由到互联网络中正确网络、进而送到该网络上正确设备的机制。

But there is an additional level of addressing that occurs at the transport layer in TCP/IP, above that of the IP address. Both of the TCP/IP transport protocols—the Transmission Control Protocol (TCP) and the User Datagram Protocol (UDP)—use the concepts of ports and sockets for virtual software addressing. Ports and sockets enable many applications to function simultaneously on an IP device.

然而，在 TCP/IP 的传输层中，在 IP 地址之上还存在着额外一层的寻址。TCP/IP 的两种传输协议——传输控制协议（TCP）和用户数据报协议（UDP）——都使用端口（port）和套接字（socket）的概念来实现虚拟软件寻址。端口和套接字使得许多应用程序能够在一台 IP 设备上同时运行。

In this chapter, I describe the special mechanism used for addressing in both TCP and UDP. I begin with a discussion of TCP/IP application processes, including the client/server nature of communication, which provides a background for explaining how ports and sockets are used. I then give an overview of the concept of ports and how they enable the multiplexing of data over an IP address. I describe the way that port numbers are categorized in ranges and assigned to server processes for common applications. I explain the concept of ephemeral port numbers used for clients. I then discuss sockets and their use for connection identification, including the means by which multiple devices can talk to a single port on another device. I then provide a summary table of the most common registered port numbers.

在本章中，我将描述 TCP 和 UDP 共同使用的这一特殊寻址机制。我首先讨论 TCP/IP 应用进程，包括通信的客户端/服务器本质，以此为解释端口和套接字的使用提供背景。接着我将概述端口的概念及其如何实现在同一个 IP 地址上对数据进行复用。然后我将描述端口号是如何按范围分类并分配给常见应用的服务器进程的，并解释供客户端使用的临时端口号的概念。之后我将讨论套接字及其在连接标识中的用途，包括多台设备如何与另一台设备上的单个端口通信。最后，我将提供一张列出最常见注册端口号的汇总表。

## TCP/IP Processes, Multiplexing, and Client/Server Application Roles / TCP/IP 进程、复用及客户端/服务器应用角色

The most sensible place to start learning about how the TCP/IP protocol suite works is by examining IP itself, as well as the support protocols that function in tandem with it at the network layer. IP is the foundation upon which most of the rest of TCP/IP is built. It is the mechanism by which data is packaged and routed throughout a TCP/IP internetwork.

学习 TCP/IP 协议族工作原理最合理的方式，是从研究 IP 本身以及在网络层与其协同工作的支持协议开始。IP 是 TCP/IP 其余大部分内容的基石，是数据在整个 TCP/IP 互联网络中被封装和路由的机制。

It makes sense, then, that when we examine the operation of TCP/IP from the perspective of IP, we talk very generically about sending and receiving datagrams. To the IP layer software that sends and receives IP datagrams, the higher-level application that datagrams come from and go to is really unimportant. To IP, a datagram is a datagram. All datagrams are packaged and routed in the same way, and IP is mainly concerned with lower-level aspects of moving them between devices in an efficient manner. It’s important to remember, however, that this is really an abstraction for the convenience of describing a layer 3 operation. It doesn’t consider how datagrams are really generated and used above layer 3.

因此，当我们从 IP 的视角考察 TCP/IP 的运行机制时，我们往往非常笼统地谈论发送和接收数据报。对于负责收发 IP 数据报的 IP 层软件而言，这些数据报究竟来自哪个高层应用程序、又将送往哪个高层应用程序，其实并不重要。在 IP 看来，数据报就是数据报。所有数据报都以相同的方式进行封装和路由，IP 主要关心的是如何以高效的方式在设备之间移动它们的底层细节。然而需要记住，这其实只是为了方便描述第 3 层操作而采用的一种抽象，它并未考虑数据报在第 3 层之上究竟是如何生成和使用的。

Layer 4 represents a transition point between the OSI model hardware-related layers (1, 2, and 3) and the software-related layers (5 to 7). This means that the TCP/IP transport layer protocols, TCP and UDP, need to pay attention to the way that software uses TCP/IP, even if IP really does not.

第 4 层代表了 OSI 模型中与硬件相关的层级（第 1、2、3 层）与与软件相关的层级（第 5 至第 7 层）之间的过渡点。这意味着，即便 IP 并不关心软件如何使用 TCP/IP，传输层协议 TCP 和 UDP 也必须关注这一点。

Ultimately, the entire point of having networks, internetworks, and protocol suites like TCP/IP is to enable networking applications. Most Internet users employ these applications on a daily basis. In fact, most of us run many different applications simultaneously. For example, you might use a web browser to check the news, a File Transfer Program (FTP) client to upload some pictures to share with family, and an Internet Relay Chat (IRC) program to discuss something with a friend or colleague. In fact, it is common to have multiple instances of a single application. The most common example is having multiple web browser windows open (I sometimes find myself with as many as 30 going at one time!).

归根结底，拥有网络、互联网络以及像 TCP/IP 这样的协议族的全部意义，就是为了支持网络应用程序。大多数互联网用户每天都在使用这些应用程序，事实上，我们大多数人还会同时运行许多不同的应用程序。例如，你可能会用 Web 浏览器看新闻，用文件传输协议（FTP）客户端上传照片与家人分享，同时还用互联网中继聊天（IRC）程序与朋友或同事讨论问题。实际上，同时运行同一个应用程序的多个实例也很常见，最常见的例子就是打开多个 Web 浏览器窗口（我有时会发现自己一次开了多达 30 个窗口！）。

### Multiplexing and Demultiplexing / 复用与解复用

Most communication in TCP/IP takes the form of exchanges of information between a program running on one device and a matching program running on another device. Each instance of an application represents a copy of that application’s software that needs to send and receive information. These application instances are commonly called processes. A TCP/IP application process is any piece of networking software that sends and receives information using the TCP/IP protocol suite. This includes classic end-user applications such as the ones described earlier, and support protocols that behave like applications when they send messages. Examples of the latter would include a network management protocol like the Simple Network Management Protocol (SNMP; see Chapters 65 through 69), or even the routing protocol Border Gateway Protocol (BGP; see Chapter 40), which sends messages using TCP the way an application does.

TCP/IP 中的大多数通信都采取这样一种形式：一台设备上运行的程序与另一台设备上对应的程序之间进行信息交换。应用程序的每一个实例都代表该应用软件的一个需要收发信息的副本。这些应用实例通常称为进程（process）。TCP/IP 应用进程是指任何使用 TCP/IP 协议族发送和接收信息的网络软件。这既包括前面提到的经典最终用户应用程序，也包括在发送消息时表现得像应用程序一样的支撑协议。后者的例子包括像简单网络管理协议（SNMP；见第 65 至第 69 章）这样的网络管理协议，甚至包括边界网关协议（BGP；见第 40 章）这样的路由协议——它像应用程序一样使用 TCP 发送消息。

So, a typical TCP/IP host has multiple processes, and each one needs to send and receive datagrams. All of these datagrams, however, must be sent using the same interface to the internetwork, using the IP layer. This means that the data from all applications (with some possible exceptions) is initially funneled down to the transport layer, where TCP or UDP handles it. From there, messages pass to the device’s IP layer, where they are packaged in IP datagrams and sent out over the internetwork to different destinations. The technical term for this is multiplexing. This term simply means combining, and its use here is a software analog to the way multiplexing is done with signals (such as how individual telephone calls are packaged).

因此，一台典型的 TCP/IP 主机会有多个进程，每个进程都需要发送和接收数据报。然而，所有这些数据报都必须通过 IP 层使用同一个互联网络接口发送出去。这意味着，来自所有应用程序的数据（除了少数可能的例外）最初都会汇集到传输层，由 TCP 或 UDP 进行处理。然后消息被传递给设备的 IP 层，在那里被封装成 IP 数据报并通过互联网络发送到不同的目的地。这一过程的技术术语叫做复用（multiplexing）。这个词本身就是“合并”的意思，它在这里的用法类似于信号复用（例如将各路电话呼叫打包在一起传输）在软件层面的类比。

A complementary mechanism is responsible for the receipt of datagrams. At the same time that the IP layer multiplexes datagrams to send from many application processes, it receives many datagrams that are intended for different processes. The IP layer must take this stream of unrelated datagrams and pass them to the correct process (through the transport layer protocol above it). This is demultiplexing, the opposite of multiplexing.

数据报的接收则由一个互补的机制负责。在 IP 层将来自多个应用进程的数据报复用后发送出去的同时，它也会收到许多发往不同进程的数据报。IP 层必须将这一串互不相关的数据报分离出来，并通过其上方的传输层协议交给正确的进程。这就是解复用（demultiplexing），即复用的逆过程。

You can see an illustration of the concept behind TCP/IP process multiplexing and demultiplexing in Figure 43-1.

你可以在图 43-1 中看到 TCP/IP 进程复用与解复用概念的示意图。

> **[Key Concept / 核心概念]** TCP/IP is designed to allow many different applications to send and receive data simultaneously using the same IP software on a given device. To accomplish this, it is necessary to multiplex transmitted data from many sources as it is passed down to the IP layer. As a stream of IP datagrams is received, it is demultiplexed and the appropriate data passed to each application software instance on the receiving host.
>
> TCP/IP 的设计宗旨是允许许多不同的应用程序在同一台设备上同时使用相同的 IP 软件来发送和接收数据。为此，在将来自多个源的数据向下传递给 IP 层时，必须对其进行复用。当接收到一个 IP 数据报流时，则必须对其进行解复用，并将相应的数据传递给接收主机上的各个应用软件实例。

### TCP/IP Client Processes and Server Processes / TCP/IP 客户端进程与服务器进程

TCP/IP software is generally asymmetric. This means that when a TCP/IP application process on one computer tries to talk to an application process on another computer, the two processes are usually not exactly the same. They are instead complements of each other, designed to function together as a team.

TCP/IP 软件通常是不对称的。这意味着当一台计算机上的 TCP/IP 应用进程试图与另一台计算机上的应用进程通信时，这两个进程通常并不完全相同；相反，它们是彼此互补的，被设计为协同工作的搭档。

As I explained in the overview description of TCP/IP in Chapter 8, most networking applications use a client/server model of operation. This term can be used to refer to the roles of computers, where a server is a relatively powerful machine that provides services to a large number of user-operated clients. It also applies to software. In a software context, a client process usually runs on a client machine and initiates contact to perform some sort of function. A server process usually runs on a hardware server, listens for requests from clients, and responds to them.

正如我在第 8 章对 TCP/IP 的概述中所解释的那样，大多数网络应用程序都采用客户端/服务器（client/server）运行模式。这一术语可以用来指代计算机的角色——服务器是一台性能相对强大的机器，为大量由用户操作的客户端提供服务；它也同样适用于软件。在软件语境中，客户端进程通常运行在客户机上，负责主动发起连接以执行某项功能；服务器进程则通常运行在硬件服务器上，负责监听来自客户端的请求并做出响应。

The classic example of this client/server operation is the World Wide Web (WWW). The Web uses the Hypertext Transfer Protocol (HTTP; see Chapter 80), which is a good example of an application protocol. A web browser is an HTTP client that normally runs on an end-user client machine. It initiates an exchange of HTTP (web) data by sending a request to a web (HTTP) server. A server process on that web server hears the request and replies either with the requested item(s)—a web page or other data—or an error message. The server is usually specifically designed to handle many incoming client requests, and in many cases, has no other use.

这种客户端/服务器操作的经典例子是万维网（WWW）。Web 使用超文本传输协议（HTTP；见第 80 章），这是应用层协议的一个典型示例。Web 浏览器是一个 HTTP 客户端，通常运行在最终用户的客户机上，它通过向 Web（HTTP）服务器发送请求来发起 HTTP（网页）数据交换。该 Web 服务器上的服务器进程收到请求后，会回复所请求的内容（网页或其他数据）或一条错误消息。服务器通常专门设计用于处理大量传入的客户端请求，在许多情况下没有其他用途。

Why am I telling you all of this in a section that is supposed to explain TCP and UDP ports? I started here because many application processes run simultaneously and have their data multiplexed for transmission. The simultaneity of application processes and the multiplexing of data are the impetus for why higher-level addressing is a necessity in TCP/IP. The client/server arrangement used by TCP/IP has an important impact on the way that ports are used and the mechanisms for how they are assigned. The next two sections explore these concepts more completely.

为什么我要在一个本来讲解 TCP 和 UDP 端口的小节里先介绍这些内容呢？因为许多应用进程同时运行，且其数据被复用来进行传输。应用进程的并发性以及数据的复用，正是 TCP/IP 必须引入更高层寻址的根本动因。此外，TCP/IP 所采用的客户端/服务器架构对端口的使用方式及分配机制也有重要影响。接下来的两节将更完整地探讨这些概念。

![Figure 43-1: Process multiplexing and demultiplexing in TCP/IP. In a typical machine that is running TCP/IP, there are many different protocols and applications running simultaneously. This example shows four different applications communicating between a client and server machine. All four are multiplexed for transmission using the same IP software and physical connection; received data is demultiplexed and passed to the appropriate application. IP, TCP, and UDP provide a way of keeping the data from each application distinct. / 图 43-1：TCP/IP 中的进程复用与解复用。在一台运行 TCP/IP 的典型机器中，同时运行着许多不同的协议和应用程序。该示例展示了四个不同的应用程序在客户机和服务器之间进行通信。这四个应用的数据全部通过相同的 IP 软件和物理连接进行复用传输；接收到的数据则被解复用并传递给对应的应用程序。IP、TCP 和 UDP 提供了一种保持各应用数据彼此区分开来的机制。](images/fig_43_1.png)

## TCP/IP Ports: TCP/UDP Addressing / TCP/IP 端口：TCP/UDP 寻址

A typical host on a TCP/IP internetwork has many different software application processes running concurrently. Each process generates data that it sends to either TCP or UDP, which then passes it to IP for transmission. The IP layer sends out this multiplexed stream of datagrams to various destinations. Simultaneously, each device’s IP layer is receiving datagrams that originated in numerous application processes on other hosts. These datagrams need to be demultiplexed so that they end up at the correct process on the device that receives them.

TCP/IP 互联网络上的一台典型主机同时运行着许多不同的软件应用进程。每个进程都会生成数据并将其发送给 TCP 或 UDP，后者再将其交给 IP 进行传输。IP 层将这个经过复用的数据报流发送到各个目的地。与此同时，每台设备的 IP 层也在接收源自其他主机上众多应用进程的数据报。这些数据报必须经过解复用，才能最终送达接收设备上的正确进程。

### Multiplexing and Demultiplexing Using Ports / 使用端口进行复用与解复用

The question is how do we demultiplex a sequence of IP datagrams that need to go to many different application processes? Let’s consider a particular host with a single network interface bearing the IP address 24.156.79.20. Normally, every datagram received by the IP layer will have this value in the IP Destination Address field. The consecutive datagrams that IP receives may contain a piece of a file you are downloading with your web browser, an email your brother sent to you, and a line of text a buddy wrote in an IRC chat channel. How does the IP layer know which datagrams go where if they all have the same IP address?

问题在于，我们如何对需要送往许多不同应用进程的一系列 IP 数据报进行解复用？假设有一台主机，它只有一个网络接口，IP 地址为 24.156.79.20。通常，该主机 IP 层收到的每一个数据报在其 IP 目标地址字段中都会带有这个值。IP 连续收到的数据报可能分别包含你正在用 Web 浏览器下载的文件片段、你哥哥发给你的一封电子邮件，以及好友在 IRC 聊天频道里发来的一行文字。既然它们都具有相同的 IP 地址，IP 层怎么知道哪些数据报应该送往何处呢？

The first part of the answer lies in the Protocol field included in the header of each IP datagram. This field carries a code that identifies the protocol that sent the data in the datagram to IP. Since most end-user applications use TCP or UDP at the transport layer, the Protocol field in a received datagram tells IP to pass data to either TCP or UDP as appropriate. Of course, this just defers the problem to the transport layer.

答案的第一部分在于每个 IP 数据报首部中包含的“协议”（Protocol）字段。该字段携带一个代码，用于标识将此数据报中的数据交给 IP 的上层协议。由于大多数最终用户应用程序在传输层使用 TCP 或 UDP，收到的数据报中的协议字段会指示 IP 根据具体情况将数据传递给 TCP 或 UDP。当然，这只是把问题推迟到了传输层。

Many applications use both TCP and UDP at once. This means that TCP or UDP must figure out which process to send the data to. To make this possible, an additional addressing element is necessary. This address allows a more specific location—a software process—to be identified within a particular IP address. In TCP/IP, this transport layer address is called a port.

许多应用程序会同时使用 TCP 和 UDP。这意味着 TCP 或 UDP 必须弄清楚要把数据交给哪个进程。为了实现这一点，还需要一个额外的寻址元素。这个地址用于在某个特定 IP 地址内部标识更具体的位置——即某个软件进程。在 TCP/IP 中，这种传输层地址称为端口（port）。

### Source Port and Destination Port Numbers / 源端口号与目标端口号

In UDP and TCP messages two addressing fields appear: a source port and a destination port. These are analogous to the source address and destination address fields at the IP level, but at a higher level of detail. They identify the originating process on the source machine and the destination process on the destination machine. The TCP or UDP software fills them in before transmission, and they direct the data to the correct process on the destination device.

在 UDP 和 TCP 消息中会出现两个寻址字段：源端口（source port）和目标端口（destination port）。它们类似于 IP 层的源地址和目标地址字段，但粒度更细。它们分别标识源机器上的发起进程和目标机器上的接收进程。TCP 或 UDP 软件会在传输前填写这两个字段，从而引导数据送达目标设备上的正确进程。

> **[Note / 注意]** The term port has many meanings aside from this one in TCP/IP. For example, a physical outlet in a network device is often called a port. Usually, you can discern whether the port in question refers to a hardware port or a software port from the context.
>
> 除了在 TCP/IP 中的这一含义外，“端口”（port）一词还有许多其他含义。例如，网络设备上的物理插口也常被称为端口。通常你可以根据上下文判断所讨论的端口是指硬件端口还是软件端口。

TCP and UDP port numbers are 16 bits in length. Valid port numbers can theoretically take on values from 0 to 65,535. As you will see in the next section, these values are divided into ranges for different purposes, with certain ports reserved for particular uses.

TCP 和 UDP 端口号的长度均为 16 比特，因此有效端口号理论上可取 0 到 65,535 之间的值。正如你将在下一节中看到的，这些值按不同用途划分为若干范围，其中某些端口被保留用于特定用途。

One fact that is sometimes a bit confusing is that both UDP and TCP use the same range of port numbers, but they are independent. In theory, it is possible for UDP port number 77 to refer to one application process and TCP port number 77 to refer to an entirely different one. There is no ambiguity, at least to the computers, because as mentioned earlier, each IP datagram contains a Protocol field that specifies whether it is carrying a TCP message or a UDP message. IP passes the datagram to either TCP or UDP, which sends the message on to the right process using the port number in the TCP or UDP header. This mechanism is illustrated in Figure 43-2.

有一个事实有时会让人感到困惑：UDP 和 TCP 虽然使用相同的端口号范围，但彼此是独立的。理论上，UDP 端口号 77 可以指向一个应用进程，而 TCP 端口号 77 可以指向完全不同的另一个应用进程。至少对计算机而言这并不存在歧义，因为正如前面提到的，每个 IP 数据报都包含一个协议字段，用来指明其承载的是 TCP 消息还是 UDP 消息。IP 会将数据报交给 TCP 或 UDP，随后 TCP 或 UDP 再根据自身首部中的端口号将消息转发给正确的进程。这一机制如图 43-2 所示。

![Figure 43-2: TCP/IP process multiplexing/demultiplexing using TCP/UDP ports. A more concrete version of Figure 43-1, this figure shows how TCP and UDP ports accomplish software multiplexing and demultiplexing. Again there are four different TCP/IP applications communicating, but this time I am showing only the traffic going from the client to the server. Two of the applications use TCP, and two use UDP. Each application on the client sends messages using a specific TCP or UDP port number. The server’s UDP or TCP software uses these port numbers to pass the datagrams to the appropriate application process. / 图 43-2：使用 TCP/UDP 端口实现的 TCP/IP 进程复用/解复用。作为图 43-1 的更具体版本，该图展示了 TCP 和 UDP 端口如何完成软件层面的复用与解复用。图中同样有四个不同的 TCP/IP 应用程序在进行通信，但这次仅展示从客户端到服务器的流量。其中两个应用使用 TCP，另外两个使用 UDP。客户端上的每个应用都使用特定的 TCP 或 UDP 端口号发送消息，服务器上的 UDP 或 TCP 软件则根据这些端口号将数据报传递给相应的应用进程。](images/fig_43_2.png)

In practice, having TCP and UDP use different port numbers is confusing, especially for the reserved port numbers that common applications use. To avoid confusion, by convention, most reserved port numbers are reserved for both TCP and UDP. For example, port 80 is reserved for HTTP for both TCP and UDP, even though HTTP only uses TCP. We’ll examine this in greater detail in the following section.

在实践中，如果让 TCP 和 UDP 为不同的应用使用相同的端口号容易引起混淆，对于常见应用使用的保留端口号尤其如此。为避免混乱，按照惯例，大多数保留端口号会同时为 TCP 和 UDP 保留。例如，端口 80 在 TCP 和 UDP 上都被保留给 HTTP，尽管 HTTP 实际上只使用 TCP。我们将在下一节对此做更详细的探讨。

> **[Key Concept / 核心概念]** TCP/IP transport layer addressing is accomplished by using TCP and UDP ports. Each port number within a particular IP device identifies a particular software process.
>
> TCP/IP 的传输层寻址是通过使用 TCP 和 UDP 端口来实现的。在某台特定 IP 设备内部，每个端口号都标识着一个特定的软件进程。

### Summary of Port Use for Datagram Transmission and Reception / 数据报收发过程中端口使用总结

Here’s how transport layer addressing (port addressing) works in TCP and UDP:

以下是 TCP 和 UDP 中传输层寻址（端口寻址）的工作流程：

- **Sending Datagrams:** An application specifies the source and destination port it wishes to use for the communication. The port numbers are encoded into the TCP or UDP header, depending on which transport layer protocol the application is using. When TCP or UDP passes data to IP, IP indicates the protocol type that’s appropriate for TCP or UDP in the Protocol field of the IP datagram. The source and destination port numbers are encapsulated as part of the TCP or UDP message, within the IP datagram’s data area.

- **发送数据报：** 应用程序指定本次通信要使用的源端口和目标端口。根据应用程序所使用的传输层协议，这些端口号被编码进 TCP 或 UDP 首部中。当 TCP 或 UDP 将数据交给 IP 时，IP 会在 IP 数据报的协议字段中填入与 TCP 或 UDP 对应的协议类型。源端口号和目标端口号作为 TCP 或 UDP 消息的一部分，被封装在 IP 数据报的数据区域内。

- **Receiving Datagrams:** The IP software receives the datagram, inspects the Protocol field, and decides which protocol the datagram belongs to (in this case, TCP or UDP). TCP or UDP receives the datagram and passes its contents to the appropriate process based on the destination port number.

- **接收数据报：** IP 软件收到数据报后，检查其协议字段并确定该数据报属于哪个协议（在此为 TCP 或 UDP）。TCP 或 UDP 接收到该数据报后，根据其中的目标端口号将其内容传递给相应的应用进程。

> **[Key Concept / 核心概念]** Application process multiplexing and demultiplexing in TCP/IP is implemented using the IP Protocol field and the UDP/TCP Source Port and Destination Port fields. Upon transmission, the Protocol field is given a number to indicate whether TCP or UDP was used, and the port numbers are filled in to indicate the sending and receiving software process. The device receiving the datagram uses the Protocol field to determine whether TCP or UDP was used and then passes the data to the software process that the destination port number indicates.
>
> TCP/IP 中的应用进程复用与解复用是通过 IP 协议字段以及 UDP/TCP 的源端口和目标端口字段来实现的。在发送时，协议字段被赋予一个编号以指明使用的是 TCP 还是 UDP，同时填入源和目标端口号以指明发送方和接收方的软件进程。接收数据报的设备利用协议字段判断使用的是 TCP 还是 UDP，然后根据目标端口号将数据传递给对应的软件进程。

## TCP/IP Application Assignments and Server Port Number Ranges / TCP/IP 应用分配与服务器端口号范围

The port numbers I just discussed provide a method of transport layer addressing that allows many applications to use TCP and UDP simultaneously. By specifying the appropriate destination port number, an application sending data can be sure that the right process on the destination device will receive the message. Unfortunately, there’s still a problem to be solved.

刚才讨论的端口号提供了一种传输层寻址方法，允许多个应用程序同时使用 TCP 和 UDP。只要指定正确的目标端口号，发送数据的应用程序就能确保目标设备上的正确进程会收到该消息。不幸的是，这里还有一个问题有待解决。

Let’s go back to using the World Wide Web. You fire up a web browser, which is client software that sends requests using HTTP. You need to know the IP address of the website you want to access, or you may have the Domain Name System (DNS) supply the IP address to you automatically. Once you have the address, the web browser can generate an HTTP message and send it to the website’s IP address. This HTTP message is intended for the web server process on the site you are trying to reach. The problem is how does the web browser (client process) know which port number has been assigned to the server process on the website? Port numbers can range from 0 to 65535, which means a lot of choices. And, in theory, every website could assign a different port number to its web server process.

让我们再回到使用万维网的例子。你启动 Web 浏览器（即使用 HTTP 发送请求的客户端软件），需要知道要访问的网站的 IP 地址，或者由域名系统（DNS）自动为你提供该 IP 地址。一旦有了地址，Web 浏览器就可以生成一条 HTTP 消息并发送到该网站的 IP 地址。这条 HTTP 消息是发给目标网站上的 Web 服务器进程的。问题在于：Web 浏览器（客户端进程）怎么知道该网站把哪个端口号分配给了它的服务器进程？端口号的范围是 0 到 65535，选择非常多；而且理论上每个网站都可以为自己的 Web 服务器进程分配不同的端口号。

There are a couple of different ways to resolve this problem. TCP/IP takes what is probably the simplest possible approach: It reserves certain port numbers for particular applications.

解决这一问题有几种不同的方法。TCP/IP 采用了可能是最简单的一种做法：为特定的应用程序保留固定的端口号。

### Reserved Port Numbers / 保留端口号

Server processes, which listen for requests for that application and then respond to them, assign each common application a specific port number. To avoid chaos, the software that implements a particular server process normally uses the same reserved port number on every IP device so that clients can find it easily.

负责监听特定应用请求并做出响应的服务器进程，会为每种常见应用分配一个特定的端口号。为了避免混乱，实现特定服务器进程的软件通常在每台 IP 设备上都使用同一个保留端口号，以便客户端能够轻松找到它。

In the example of accessing a website with a web browser, the reserved port number for HTTP is 80. Every web browser knows that web designers design websites to listen for requests sent to port 80. The web browser will thus use this value in requests to ensure that the IP and TCP software on the web browser directs these HTTP messages to the web server software. It is possible for a particular web server to use a different port number, but in this case, the web server must inform the user of this number somehow, and must explicitly tell the web browser to use it instead of the default port number (80).

在用 Web 浏览器访问网站的例子中，HTTP 的保留端口号是 80。每个 Web 浏览器都知道网站会监听发送到端口 80 的请求，因此浏览器会在请求中使用该值，以确保浏览器端的 IP 和 TCP 软件将这些 HTTP 消息引导至 Web 服务器软件。某个特定的 Web 服务器当然也可以使用其他端口号，但在这种情况下，它必须以某种方式将该端口号告知用户，并明确指示 Web 浏览器使用这个端口而非默认端口 80。

> **[Key Concept / 核心概念]** To allow client devices to establish connections to TCP/IP servers more easily, server processes for common applications use universal server port numbers. Clients are preprogrammed to know to use the port numbers by default.
>
> 为了让客户端设备更方便地与 TCP/IP 服务器建立连接，常见应用的服务器进程使用通用的服务器端口号。客户端在编写时就已预先知晓这些端口号，并默认使用它们。

In order for this system to work well, universal agreement on port assignments is essential. Thus, this becomes another situation where a central authority is needed to manage a list of port assignments that everyone uses. For TCP/IP, it is the same authority responsible for the assignment and coordination of other centrally managed numbers, including IP addresses, IP protocol numbers, and so forth: the Internet Assigned Numbers Authority (IANA; see Chapter 3).

为了使这套机制良好运转，各方必须对端口分配达成普遍共识。因此，这又需要一个中央权威机构来管理所有人都使用的端口分配列表。对于 TCP/IP 而言，这个机构正是负责分配和协调 IP 地址、IP 协议号等其他集中管理编号的同一个组织：互联网数字分配机构（IANA；见第 3 章）。

### TCP/UDP Port Number Ranges / TCP/UDP 端口号范围

As you have seen, there are 65,536 port numbers that can be used for processes. But there are also a fairly large number of TCP/IP applications, and the list grows every year. IANA needs to carefully manage the port number address space in order to ensure that port numbers are not wasted on protocols that won’t be widely used. IANA also needs to provide flexibility for organizations that must make use of obscure applications. To this end, the full spectrum of TCP and UDP port numbers is divided into three ranges:

如你所见，可供进程使用的端口号共有 65,536 个。但是 TCP/IP 应用程序的数量也相当庞大，而且每年都在增长。IANA 需要谨慎管理端口号地址空间，以确保端口号不会被浪费在不会广泛使用的协议上；同时，它也需要为那些必须使用冷门应用程序的组织提供灵活性。为此，TCP 和 UDP 端口号的整个范围被划分为三个区间：

- **Well-Known (Privileged) Port Numbers (0 to 1023):** IANA manages these port numbers and reserves them for only the most universal TCP/IP applications. The IANA assigns these port numbers only to protocols that have been standardized using the TCP/IP RFC process, protocols that are in the process of being standardized, or protocols that are likely to be standardized in the future. On most computers, only server processes run by system administrators or privileged users use these port numbers. These processes generally correspond to processes that implement key IP applications, such as web servers, FTP servers, and the like. For this reason, these processes are sometimes called system port numbers.

- **熟知（特权）端口号（0 到 1023）：** 这些端口号由 IANA 管理，仅保留给最通用的 TCP/IP 应用程序。IANA 只将这些端口号分配给已通过 TCP/IP RFC 流程标准化、正在标准化或将来很可能标准化的协议。在大多数计算机上，只有由系统管理员或特权用户运行的服务器进程才能使用这些端口号。这些进程通常对应于核心 IP 应用程序（如 Web 服务器、FTP 服务器等），因此有时也被称为系统端口号。

- **Registered (User) Port Numbers (1024 to 49151):** There are many applications that need to use TCP/IP, but are not specified in RFCs or are not as universally used as other applications, so they do not warrant a worldwide well-known port number. To ensure that these various applications do not conflict with each other, IANA uses the bulk of the overall port number range for registered port numbers. Anyone who creates a viable TCP/IP server application can request to reserve one of these port numbers, and if the request is approved, the IANA will register that port number and assign it to the application. Any user on a system can generally access registered port numbers; thus they are sometimes called user port numbers.

- **注册（用户）端口号（1024 到 49151）：** 有许多应用程序需要使用 TCP/IP，但并未写入 RFC 规范，或者不像其他应用那样广泛普及，因此不足以获得全球通用的熟知端口号。为了防止这些应用之间发生冲突，IANA 将整个端口号范围中的绝大部分划为注册端口号。任何开发出可用 TCP/IP 服务器应用的人都可以申请保留其中某个端口号；一旦获得批准，IANA 就会将该端口号注册并分配给该应用。系统上的任何普通用户通常都可以访问注册端口号，因此它们有时也被称为用户端口号。

- **Private/Dynamic Port Numbers (49152 to 65535):** IANA neither reserves nor maintains these ports. Anyone can use them for any purpose without registration, so they are appropriate for a private protocol that only a particular organization uses.

- **私有/动态端口号（49152 到 65535）：** IANA 既不保留也不维护这些端口。任何人都可以在无需注册的情况下将它们用于任何用途，因此非常适合仅在特定组织内部使用的私有协议。

> **[Key Concept / 核心概念]** IANA manages port-number assignments to ensure universal compatibility around the global Internet. The numbers are divided into three ranges: well-known port numbers used for the most common applications, registered port numbers for other applications, and private/dynamic port numbers that can be used without IANA registration.
>
> IANA 负责管理端口号分配，以确保全球互联网上的普遍兼容性。这些编号划分为三个范围：用于最常见应用的熟知端口号、用于其他应用的注册端口号，以及无需向 IANA 注册即可使用的私有/动态端口号。

Use of these ranges ensures that there will be universal agreement on how to access a server process for the most common TCP/IP protocols. They also allow flexibility for special applications. Most of the TCP/IP applications and application protocols use numbers in the well-known port number range for their servers. These port numbers are not generally used for client processes, but there are some exceptions. For example, port 68 is reserved for a client using the Bootstrap Protocol (BOOTP) or Dynamic Host Configuration Protocol (DHCP).

使用这些范围确保了各方在如何访问最常见 TCP/IP 协议的服务器进程上达成普遍一致，同时也为特殊应用保留了灵活性。大多数 TCP/IP 应用程序及应用层协议为其服务器选用熟知端口号范围内的编号。这些端口号通常不用于客户端进程，但也存在少数例外：例如，端口 68 就是为使用引导协议（BOOTP）或动态主机配置协议（DHCP）的客户端保留的。

## TCP/IP Client (Ephemeral) Ports and Client/Server Application Port Use / TCP/IP 客户端（临时）端口与客户端/服务器应用端口使用

The significance of the asymmetry between clients and servers in TCP/IP becomes evident when you examine in detail how port numbers are used. Since clients initiate application data transfers using TCP and UDP, they need to know the port number of the server process. Consequently, servers are required to use universally known port numbers. Thus, well-known and registered port numbers identify server processes. Clients that send requests use the well-known or registered port number as the destination port number.

当你仔细观察端口号的使用方式时，TCP/IP 中客户端与服务器之间这种不对称性的意义就显而易见了。由于客户端通过 TCP 和 UDP 发起应用数据传输，它们必须知道服务器进程的端口号。因此，服务器被要求使用全球公认的端口号。也就是说，熟知端口号和注册端口号用于标识服务器进程；客户端发送请求时，将熟知或注册端口号作为目标端口号。

In contrast, servers respond to clients; they do not initiate contact with them. Thus, the client doesn’t need to use a reserved port number. In fact, this is really an understatement. A server shouldn’t use a well-known or registered port number to send responses back to clients because it is possible for a particular device to have client and server software from the same protocol running on the same machine. If a server received an HTTP request on port 80 of its machine and sent the reply back to port 80 on the client machine, the server would be sending the reply to the client machine’s HTTP server process (if present), rather than the client process that sent the initial request.

相比之下，服务器只是响应客户端，并不主动发起联系。因此，客户端不需要使用保留端口号。实际上，说“不需要”还算轻的——服务器绝不应该使用熟知或注册端口号向客户端发回响应，因为同一台设备上很可能同时运行着同一协议的客户端和服务器软件。如果服务器在其机器的 80 端口上收到 HTTP 请求，却把回复发回客户端机器的 80 端口，那么服务器就会把回复发送给客户端机器上的 HTTP 服务器进程（如果有的话），而不是发送初始请求的那个客户端进程。

To know where to send the reply, the server must know the port number the client is using. The client supplies the port number as the source port in the request, and then the server uses the source port as the destination port to send the reply. Client processes don’t use well-known or registered ports. Instead, each client process is assigned a temporary port number for its use. This is commonly called an ephemeral port number.

为了知道该把回复发往何处，服务器必须知道客户端正在使用的端口号。客户端在请求中将自己的端口号作为源端口提供出来，服务器随后便把该源端口作为目标端口来发送回复。客户端进程不使用熟知或注册端口；相反，每个客户端进程都会被分配一个临时端口号供其使用，这通常称为临时端口号（ephemeral port number）。

> **[Note / 注意]** Your $10 word for the day: ephemeral: “short-lived; existing or continuing for a short time only.” — Webster’s Revised Unabridged Dictionary.
>
> 今日高阶词汇：ephemeral（临时的、短暂的）：“短命的；仅存在或持续很短时间的。”——引自《韦氏修订无删节词典》。

### Ephemeral Port Number Assignment / 临时端口号的分配

The TCP/IP software assigns ephemeral port numbers as needed to processes. Obviously, each client process that’s running concurrently needs to use a unique ephemeral port number, so the TCP and UDP layers must keep track of which ones are in use. The TCP/IP software generally assigns these port numbers in a pseudo-random manner from a reserved pool of numbers. I say pseudo-random because there is no specific meaning to an ephemeral port number that is assigned to a process, so the TCP/IP software could select a random one for each client process. However, since it is necessary to reuse the port numbers in this pool over time, many implementations use a set of rules to minimize the chance of confusion due to reuse.

TCP/IP 软件会根据需要为进程分配临时端口号。显然，每个并发运行的客户端进程都需要使用唯一的临时端口号，因此 TCP 和 UDP 层必须追踪哪些端口正在使用中。TCP/IP 软件通常从预留的端口池中以伪随机方式分配这些端口号。我之所以说是“伪随机”，是因为分配给进程的临时端口号本身并没有特定含义，因此 TCP/IP 软件理论上可以为每个客户端进程随机挑选一个；然而，由于端口池中的编号最终需要重复使用，许多实现会采用一套规则来尽量降低因端口复用而导致混淆的可能性。

Consider a client process that used only ephemeral port number 4121 to send a request. The client process received a reply and then terminated. Suppose you immediately reallocate 4121 to some other process. However, the prior user of port 4121 accesses the server, which for some reason sends an extra reply. The reply would go to the new process, thereby creating confusion. To avoid this, it is wise to wait as long as possible before reusing port number 4121 for another client process. Some implementations will therefore cycle through the port numbers in order to ensure that the maximum amount of time elapses between consecutive uses of the same ephemeral port number.

试想一个客户端进程曾使用临时端口号 4121 发送请求，收到回复后便终止了。假设你立即把 4121 重新分配给另一个进程，然而前一个使用 4121 端口的会话所访问的服务器出于某种原因又发来了一条额外的回复。这条回复就会被送到新进程手里，从而造成混乱。为了避免这种情况，明智的做法是在将端口号 4121 重新分配给另一个客户端进程之前尽可能多等待一段时间。因此，有些实现会按顺序循环使用端口号，以确保同一个临时端口号两次连续使用之间的间隔时间达到最长。

> **[Key Concept / 核心概念]** Well-known and registered port numbers are needed for server processes since a client must know the server’s port number to initiate contact. On the other hand, client processes can use any port number. Each time a client process initiates a UDP or TCP communication, the TCP/IP software assigns it a temporary, or ephemeral, port number to use for that conversation. The TCP/IP software assigns these port numbers in a pseudo-random way because the exact number that the software uses is not important as long as each process has a different number.
>
> 服务器进程需要熟知端口号和注册端口号，因为客户端必须知道服务器的端口号才能发起联系。另一方面，客户端进程可以使用任意端口号。每当客户端进程发起 UDP 或 TCP 通信时，TCP/IP 软件都会为其分配一个用于该次对话的临时端口号（ephemeral port number）。TCP/IP 软件以伪随机方式分配这些端口号，因为只要每个进程使用不同的编号，具体选用哪个编号并不重要。

### Ephemeral Port Number Ranges / 临时端口号范围

The range of port numbers that TCP/IP software uses for ephemeral ports on a device also depends on the implementation. The TCP/IP implementation in Berkeley Standard Distribution (BSD) UNIX established the classic ephemeral port range. BSD UNIX defined it as 1024 to 4999, thereby providing 3,976 ephemeral ports. This seems like a very large number, and it is indeed usually more than enough for a typical client. However, the size of this number can be deceiving. Many applications use more than one process, and it is theoretically possible to run out of ephemeral port numbers on a very busy IP device. For this reason, most of the time, the ephemeral port number range can be changed. The default range may be different for other operating systems.

设备上 TCP/IP 软件用于临时端口的端口号范围也取决于具体实现。伯克利标准发行版（BSD）UNIX 中的 TCP/IP 实现确立了经典的临时端口范围，将其定义为 1024 到 4999，共提供 3,976 个临时端口。这看起来是一个很大的数字，对于典型客户端而言确实通常绰绰有余。不过，这个数字的大小可能会给人以误导：许多应用程序会使用不止一个进程，在一台非常繁忙的 IP 设备上，理论上是有可能耗尽临时端口号的。出于这个原因，大多数情况下临时端口号范围都是可以修改的，其他操作系统的默认范围也可能会有所不同。

Just as well-known and registered port numbers are used for server processes, ephemeral port numbers are for client processes only. This means that the use of a range of addresses from 1024 to 4999 does not conflict with the use of that same range for registered port numbers. I discussed this in the previous section, “Ephemeral Port Number Assignment.”

正如熟知端口号和注册端口号用于服务器进程一样，临时端口号仅用于客户端进程。这意味着将 1024 到 4999 的地址范围用作临时端口，并不会与同一范围用于注册端口号产生冲突。我在上一节“临时端口号的分配”中已对此有所讨论。

### Port Number Use During a Client/Server Exchange / 客户端/服务器交换过程中的端口号使用

Now let’s return to the matter of client/server application message exchange. Once a client is assigned an ephemeral port number, that port number is used as the source port in the client’s request TCP/UDP message. The server receives the request and then generates a reply. In forming this response message, the server swaps the source and destination port numbers, just as it does the source and destination IP addresses. So the server’s reply is sent from the well-known or registered port number on the server process back to the ephemeral port number on the client machine.

现在让我们回到客户端/服务器应用消息交换的问题。一旦客户端被分配了一个临时端口号，该端口号就会作为客户端请求 TCP/UDP 消息中的源端口。服务器收到请求后生成回复。在构造这条响应消息时，服务器会像交换源 IP 地址和目标 IP 地址一样，交换源端口号和目标端口号。因此，服务器的回复是从服务器进程所在的熟知或注册端口号发回给客户端机器上的临时端口号。

Now back to the web browser example. The web browser, with IP address 177.41.72.6, wants to send an HTTP request to a particular website at IP address 41.199.222.3. The TCP/IP software sends the HTTP request with a destination port number of 80 (the one reserved for HTTP servers). The TCP/IP software allocates the source port number from a pool of ephemeral ports; let’s say it’s port 3022. When the HTTP request arrives at the web server, it is conveyed to port 80 where the HTTP server receives it. That process generates a reply and sends it back to 177.41.72.6, using destination port 3022 and source port 80. The two processes can exchange information back and forth each time the TCP/IP software swaps the source port number and destination port number along with the source and destination IP addresses. This example is illustrated in Figure 43-3.

让我们再回到 Web 浏览器的例子。IP 地址为 177.41.72.6 的 Web 浏览器想要向 IP 地址为 41.199.222.3 的特定网站发送 HTTP 请求。TCP/IP 软件发送该 HTTP 请求时，将目标端口号设为 80（为 HTTP 服务器保留的端口），并从临时端口池中分配源端口号（假设为 3022）。当该 HTTP 请求到达 Web 服务器时，它被交给 80 端口，由 HTTP 服务器进程接收。该进程生成回复，然后使用目标端口 3022 和源端口 80 将回复发回给 177.41.72.6。每当 TCP/IP 软件同时交换源/目标端口号以及源/目标 IP 地址时，这两个进程就可以来回交换信息。该示例如图 43-3 所示。

![Figure 43-3: TCP/IP client/server application port mechanics. This highly simplified example shows how clients and servers use port numbers for a request/reply exchange. The client is making an HTTP request and sends it to the server at HTTP’s well-known port number, 80. Its port number for this exchange is the pseudo-randomly selected port 3022 from the request. / 图 43-3：TCP/IP 客户端/服务器应用端口工作机制。这个高度简化的示例展示了客户端和服务器如何在请求/回复交换中使用端口号。客户端发起 HTTP 请求并将其发送到服务器上 HTTP 的熟知端口号 80，而在此次交换中客户端自身使用的端口号是从请求中伪随机选出的端口 3022。](images/fig_43_3.png)

> **[Key Concept / 核心概念]** In most TCP/IP client/server communications, the client uses a random ephemeral port number and sends a request to the appropriate reserved port number at the server’s IP address. The server sends its reply back to whatever port number it finds in the Source Port field of the request.
>
> 在大多数 TCP/IP 客户端/服务器通信中，客户端使用随机的临时端口号，并向服务器 IP 地址上相应的保留端口号发送请求。服务器则根据请求的源端口字段中找到的端口号将回复发回给客户端。

## TCP/IP Sockets and Socket Pairs: Process and Connection Identification / TCP/IP 套接字与套接字对：进程与连接标识

In this chapter, I have discussed the key difference between addressing at the level of IP and addressing with regard to application processes. To summarize, at layer 3 an IP address is all that is really important for properly transmitting data between IP devices. In contrast, application protocols must be concerned with the port assigned to each instance of the application so that the protocols can properly use TCP or UDP.

在本章中，我讨论了 IP 层寻址与应用进程层面寻址之间的关键区别。概括而言，在第 3 层，要在 IP 设备之间正确传输数据，唯一真正重要的是 IP 地址；相比之下，应用层协议必须关注分配给每个应用实例的端口号，以便能够正确地使用 TCP 或 UDP。

So, the overall identification of an application process actually uses the combination of the IP address of the host it runs on—or the network interface over which it is talking, to be more precise—and the port number that has been assigned to it. This combined address is called a socket. Sockets are specified using the notation `<IP Address>:<Port Number>`. For example, if you have a website running on IP address 41.199.222.3, the socket corresponding to the HTTP server for that site would be `41.199.222.3:80`.

因此，一个应用进程的完整标识实际上是它所在主机的 IP 地址（更准确地说是它进行通信所使用的网络接口的 IP 地址）与分配给它的端口号的组合。这种组合地址称为套接字（socket）。套接字使用 `<IP 地址>:<端口号>` 的表示法。例如，如果你有一个运行在 IP 地址 `41.199.222.3` 上的网站，那么该网站 HTTP 服务器对应的套接字就是 `41.199.222.3:80`。

> **[Key Concept / 核心概念]** The overall identifier of a TCP/IP application process on a device is the combination of its IP address and port number, which is called a socket.
>
> 设备上某个 TCP/IP 应用进程的完整标识符是其 IP 地址与端口号的组合，称为套接字（socket）。

You will also sometimes see a socket specified using a host name instead of an IP address, like this: `<Host Name>:<Port Number>`. To use this descriptor, the web browser must first resolve the name to an IP address using DNS. For example, you might find a website URL such as `http://www.thisisagreatsite.com:8080`. This tells the web browser to resolve the name `www.thisisagreatsite.com` first to an IP address using DNS. Then it tells the browser to send a request to that address using the nonstandard server port 8080, which the browser occasionally uses instead of port 80. (See Chapter 70’s discussion of application layer addressing using URLs for more information.)

有时你还会看到使用主机名而非 IP 地址来表示套接字，格式如下：`<主机名>:<端口号>`。要使用这种描述符，Web 浏览器必须先通过 DNS 将主机名解析为 IP 地址。例如，你可能会见到类似 `http://www.thisisagreatsite.com:8080` 的网站 URL。它告诉 Web 浏览器首先使用 DNS 将 `www.thisisagreatsite.com` 解析为 IP 地址，然后使用非标准服务器端口 8080（有时会用来替代默认的 80 端口）向该地址发送请求。（更多信息请参阅第 70 章关于使用 URL 进行应用层寻址的讨论。）

The socket is a fundamental concept to the operation of TCP/IP application software. In fact, it is the basis for an important TCP/IP application program interface (API) with the same name: sockets. A version of this API for Windows is called Windows Sockets or Winsock, which you may have heard of before. These APIs allow application programs to easily use TCP/IP to communicate.

套接字是 TCP/IP 应用软件运行中的一个基础概念。事实上，它还是一个与之同名的关键 TCP/IP 应用程序编程接口（API）的基础，即套接字（sockets）API。你可能听说过该 API 在 Windows 上的版本，名为 Windows Sockets（或 Winsock）。这些 API 使应用程序能够方便地利用 TCP/IP 进行通信。

So the exchange of data between a pair of devices consists of a series of messages sent from a socket on one device to a socket on the other. Each device will normally have multiple simultaneous conversations going on. In the case of TCP, a connection is established for each pair of devices for the duration of the communication session. These connections must be managed, and this requires that they be uniquely identified. This is done using the socket identifiers for each of the two devices that are connected.

因此，一对设备之间的数据交换由一系列从一台设备上的套接字发送到另一台设备上的套接字的消息组成。每台设备通常都会同时进行多个对话。对于 TCP 而言，在通信会话持续期间会为每一对通信方建立一条连接。这些连接必须得到管理，因此需要对它们进行唯一标识。这一标识正是通过相连两台设备各自的套接字标识符来实现的。

> **[Key Concept / 核心概念]** Each device may have multiple TCP connections active at any given time. Each connection is uniquely identified using the combination of the client socket and server socket, which in turn contains four elements: the client IP address and port, and the server IP address and port.
>
> 每台设备在任意时刻都可能有多条处于活动状态的 TCP 连接。每条连接都由客户端套接字和服务器套接字的组合唯一标识，而该组合又包含四个要素：客户端 IP 地址和端口，以及服务器 IP 地址和端口。

Let’s return to the example in Figure 43-3. You are sending an HTTP request from your client at 177.41.72.6 to the website at 41.199.222.3. The server for that website will use well-known port number 80, so its socket is 41.199.222.3:80, as you saw before. You have been ephemeral port number 3022 for the web browser, so the client socket is 177.41.72.6:3022. The overall connection between these devices can be described using this socket pair: `(41.199.222.3:80, 177.41.72.6:3022)`.

让我们回到图 43-3 的例子。你从 IP 为 `177.41.72.6` 的客户端向 IP 为 `41.199.222.3` 的网站发送 HTTP 请求。如前所述，该网站的服务器使用熟知端口号 80，因此其套接字为 `41.199.222.3:80`；你的 Web 浏览器被分配了临时端口号 3022，因此客户端套接字为 `177.41.72.6:3022`。这两台设备之间的整个连接可以用以下套接字对（socket pair）来描述：`(41.199.222.3:80, 177.41.72.6:3022)`。

For much more on how TCP identifies connections, see the topic on TCP ports and connection identification in Chapter 46.

关于 TCP 如何标识连接的更多详细内容，请参阅第 46 章中“TCP 端口与连接标识”主题。

Unlike TCP, UDP is a connectionless protocol, so it obviously doesn’t use connections. The pair of sockets on the sending and receiving devices can still be used to identify the two processes that are exchanging data, but because there are no connections, the socket pair doesn’t have the significance that it does in TCP.

与 TCP 不同，UDP 是无连接协议，因此它显然不使用连接。发送方和接收方设备上的套接字对仍然可以用来标识正在交换数据的两个进程，但由于不存在连接，套接字对在 UDP 中并不具有像在 TCP 中那样重要的意义。

## Common TCP/IP Applications and Well-Known and Registered Port Numbers / 常见 TCP/IP 应用与熟知及注册端口号

The great popularity of the TCP/IP protocol suite has led to the development of literally thousands of different applications and protocols. Most of these use the client/server model of operation that I discussed earlier in this chapter. Server processes for a particular application are designed to use a particular reserved port number, and clients use an ephemeral (temporary) port number to initiate a connection to the server. To ensure that everyone agrees on which port numbers each server application should use for each application, port numbers are centrally managed by the IANA.

TCP/IP 协议族的极大普及催生了成千上万种不同的应用程序和协议。其中大多数都采用了本章前面讨论过的客户端/服务器运行模式。特定应用的服务器进程被设计为使用某个特定的保留端口号，而客户端则使用临时端口号向服务器发起连接。为了确保各方在每个服务器应用应当使用哪个端口号上达成一致，端口号由 IANA 进行集中管理。

Originally, IANA kept the list of well-known and registered port numbers in a lengthy text document along with all the many other parameters for which IANA was centrally responsible (such as IP Protocol field numbers, Type and Code field values for ICMP, and so on). These port numbers were published on a periodic basis in Internet (RFC) standards documents titled “Assigned Numbers.” This system worked fine in the early days of the Internet, but by the mid-1990s, these values were changing so rapidly that using the RFC process was not feasible. It was too much work to keep publishing them, and the RFC was practically out of date the day after it was published.

最初，IANA 将熟知端口号和注册端口号列表与它集中负责的其他众多参数（如 IP 协议字段编号、ICMP 的类型和代码字段值等）一起保存在一份冗长的文本文档中。这些端口号会定期以标题为“Assigned Numbers”（已分配编号）的互联网标准文档（RFC）的形式发布。这种机制在互联网早期运转良好，但到了 20 世纪 90 年代中期，这些数值变化得如此之快，以至于继续使用 RFC 流程已不再现实。频繁发布它们工作量太大，而且 RFC 几乎在发布次日就会过时。

The last “Assigned Numbers” standard was RFC 1700, which was published in October 1994. After that time, IANA moved to a set of World Wide Web documents that contained the parameters they manage. This allowed IANA to keep the lists constantly up-to-date, and enabled TCP/IP users to get more current information. RFC 1700 was officially obsoleted in 2002.

最后一份“Assigned Numbers”标准是 1994 年 10 月发布的 RFC 1700。此后，IANA 转向使用一组万维网文档来公布其管理的参数。这使得 IANA 能够持续保持列表为最新状态，也让 TCP/IP 用户能够获取更及时的信息。RFC 1700 于 2002 年被正式废止。

You can find complete information on all the parameters that IANA maintains at `http://www.iana.org/numbers.html`. The URL of the file that contains TCP/UDP port assignments is `http://www.iana.org/assignments/port-numbers`.

你可以在 `http://www.iana.org/numbers.html` 找到 IANA 维护的所有参数的完整信息。包含 TCP/UDP 端口分配列表的文件 URL 为 `http://www.iana.org/assignments/port-numbers`。

This document is the definitive list of all well-known and registered TCP and UDP port assignments. Each port number is assigned a short keyword with a brief description of the protocol that uses it. There are two problems with this document. First, it is incredibly long; it contains over 10,000 lines of text. Most of the protocols mentioned in those thousands of lines are for obscure applications that you have probably never heard of before (I certainly have never heard of most of them!). This makes it hard to easily see the port assignments for the protocols that are most commonly used.

该文档是所有熟知和注册 TCP 与 UDP 端口分配的权威列表。每个端口号都分配有一个简短的关键字以及使用该端口的协议的简要说明。不过，这份文档存在两个问题。首先，它极其冗长，包含超过 10,000 行文本。在这上万行中提到的绝大多数协议都是你可能从未听说过的冷门应用（我肯定也没听过其中绝大多数！），这使得人们很难一目了然地看到最常用协议的端口分配。

The other problem with this document is that it shows the same port number as reserved for both TCP and UDP for an application. As I mentioned earlier, TCP and UDP port numbers are actually independent, so, in theory, one port number could assign TCP port 80 to one server application type and UDP port 80 to another. It was believed that this would lead to confusion, so with very few exceptions, the same port number is shown in the list for the same application for both TCP and UDP. Nevertheless, showing this in the list has a drawback: You can’t tell which protocol the application actually uses, and which has just been reserved for consistency.

该文档的另一个问题是，它会为同一个应用程序同时将相同的端口号标记为由 TCP 和 UDP 保留。正如前面提到的，TCP 和 UDP 端口号实际上是彼此独立的，因此理论上可以把 TCP 80 端口分配给一种服务器应用，而把 UDP 80 端口分配给另一种。但人们认为这样做会造成混淆，因此除极少数例外外，列表中同一个应用程序的相同端口号会同时列在 TCP 和 UDP 名下。然而，这种写法有一个缺点：你无法从列表中分辨出该应用程序实际使用的是哪个协议，而哪个只是为了保持一致性而保留的。

Given all that, I have decided to include a couple of summary tables that show the well-known and registered port numbers for the most common TCP/IP applications. I have indicated whether or not the protocol uses TCP, UDP, or both. Table 43-1 lists the well-known port numbers for the most common TCP/IP application protocols.

鉴于以上原因，我决定附上两张汇总表，列出最常见 TCP/IP 应用程序的熟知端口号和注册端口号，并指明相应协议实际使用的是 TCP、UDP 还是两者皆用。表 43-1 列出了最常见 TCP/IP 应用层协议的熟知端口号。

![Table 43-1](images/table_43_1.png)

![Table 43-1 (continued)](images/table_43_1_cont.png)

The registered port numbers are by definition for protocols that are not standardized using the RFC process, so they are mostly esoteric applications, and I don’t think it’s necessary to list all of them. Table 43-2 shows a few that I feel are of particular interest.

根据定义，注册端口号是供未通过 RFC 流程标准化的协议使用的，因此其中大多数属于冷门应用，我认为没有必要全部列出。表 43-2 展示了一些我觉得特别值得关注的协议。

![Table 43-2](images/table_43_2.png)

# Chapter 44: TCP/IP User Datagram Protocol (UDP) / 第 44 章：TCP/IP 用户数据报协议（UDP）

The very fact that the TCP/IP protocol suite bears the name of the Internet Protocol (IP) and the Transmission Control Protocol (TCP) suggests that these are the two key protocols in the suite. IP resides at the network layer, and TCP is at the transport layer. It’s no wonder that many people don’t even realize that there is a second transport layer protocol in TCP/IP.

TCP/IP 协议族直接以互联网协议（IP）和传输控制协议（TCP）命名，这一事实本身就表明它们是该协议族中的两个核心协议。IP 位于网络层，而 TCP 位于传输层。难怪许多人甚至没有意识到 TCP/IP 中还存在第二个传输层协议。

Like a shy younger brother, the User Datagram Protocol (UDP) sits in the shadows while TCP gets the glory. The fancier sibling deserves much of this limelight, since TCP is arguably the more important of the two. However, UDP fills a critical niche in the TCP/IP protocol suite, because it allows many applications to work at their best when using TCP would be less than ideal.

就像一个害羞的弟弟一样，用户数据报协议（UDP）默默待在阴影里，而 TCP 却享尽了荣光。功能更华丽的兄长确实配得上大部分聚光灯，因为在这两者之中，TCP 可以说是更重要的那一个。然而，UDP 在 TCP/IP 协议族中填补了一个至关重要的生态位，因为它使许多在使用 TCP 并不理想的应用场景下能够发挥出最佳性能。

In this chapter, I discuss UDP, the simpler and less-known TCP/IP transport protocol. I begin with an overview of the protocol and describe its history and standards. I outline how UDP operates, and explain the format used for UDP messages. I conclude with a discussion of what kinds of applications use UDP and the well-known or registered ports that are assigned to them.

在本章中，我将讨论 UDP——这个更简单且鲜为人知的 TCP/IP 传输层协议。我首先概述该协议并介绍其历史与标准，接着勾勒 UDP 的运行方式并解释 UDP 消息所用的格式，最后讨论哪些类型的应用程序使用 UDP 以及分配给它们的知名端口或注册端口。

## UDP Overview, History, and Standards / UDP 概述、历史与标准

I suppose the sibling rivalry analogy I mentioned in the introduction to this section may be a bit silly. I highly doubt that protocols lie awake at night worrying about how much we use them. However, it’s interesting to discover just how important UDP really is, given how little attention it gets compared to TCP. In fact, in true older-sibling, spotlight-stealing fashion, you can’t even really understand the history of UDP without first discussing TCP.

我想我在本节引言中提到的“兄弟竞争”比喻可能有点傻气。我高度怀疑协议会在夜里辗转反侧，担心我们有多常用它们。不过，考虑到与 TCP 相比 UDP 得到的关注如此之少，发现它实际上有多重要还是挺有趣的。事实上，就像真正的哥哥总是抢尽风头一样，如果不先讨论 TCP，你甚至无法真正理解 UDP 的历史。

In Chapter 8, where I described the history of TCP/IP, I explained that very early on in the development of the protocol suite, there was only one protocol that handled the functions IP and TCP perform. This protocol, called TCP, provided network layer connectivity like IP, and also established connections, offered reliability, and took care of the typical transport layer quality requirements that you associate with modern TCP, such as flow control and retransmission handling.

在第 8 章介绍 TCP/IP 历史时，我曾解释过，在该协议族发展的极早期，只有一个协议同时承担了如今 IP 和 TCP 所执行的功能。这个当时称为 TCP 的协议不仅像 IP 一样提供网络层连通性，还负责建立连接、提供可靠性，并处理你通常与现代 TCP 联系在一起的典型传输层质量要求，如流量控制和重传处理。

It didn’t take long before the developers of the fledgling combined TCP protocol quickly realized that mixing these functions together was a mistake. While most conventional applications needed the classic transport layer reliability functions, some did not. These features introduced overhead, which was added whether or not applications actually needed the reliability features. Worse, there were some applications for which the features not only were of no value, but also were a detriment, since even a small amount of lost performance due to the overhead would be a problem.

没过多久，这个初出茅庐的组合式 TCP 协议的开发者们就很快意识到，将这些功能混在一起是个错误。尽管大多数传统应用程序需要经典的传输层可靠性功能，但有些并不需要。无论应用程序是否真的需要这些可靠性功能，它们都会带来额外开销。更糟糕的是，对于某些应用程序而言，这些功能不仅毫无价值，反而是有害的，因为哪怕开销导致的微小性能损失也会成为问题。

The solution was to separate the original protocol into IP and TCP. IP would do basic internetworking, and TCP would do the reliability features. This paved the way for the creation of an alternative transport layer protocol—UDP—for applications that didn’t want or need the features that TCP provided.

解决方案是将原始协议拆分为 IP 和 TCP：IP 负责基本的互联网络通信，TCP 负责可靠性功能。这为另一种传输层协议——UDP——的诞生铺平了道路，使其服务于那些不想要或不需要 TCP 所提供功能的应用程序。

There are two main attributes that are always associated with UDP: simple and fast. UDP is a simple protocol that uses a very straightforward messaging structure that is similar to the message format that many other TCP/IP protocols use (in contrast to the more complex data structures—streams and segments—that TCP uses). In fact, when you boil it down, UDP’s only real goal is to serve as an interface between networking application processes that are running at the higher layers, and the internetworking capabilities of IP.

有两个主要属性始终与 UDP 联系在一起：简单和快速。UDP 是一个简单的协议，它使用非常直观的消息结构，类似于许多其他 TCP/IP 协议使用的消息格式（与 TCP 所使用的更复杂的数据结构——流和段——形成鲜明对比）。事实上，归根结底，UDP 唯一真正的目标就是充当运行在更高层的网络应用进程与 IP 互联网络能力之间的接口。

Like TCP, UDP layers a method of transport layer addressing (and hence, process identification) on top of IP through the use of UDP port numbers. UDP includes an optional checksum capability for error detection, but adds virtually no other functionality.

与 TCP 一样，UDP 通过使用 UDP 端口号在 IP 之上叠加了一种传输层寻址（从而实现进程标识）的方法。UDP 包含一个用于错误检测的可选校验和功能，但几乎没有添加任何其他功能。

The best way to see the simplicity of UDP is to look at the standards that define it. Or rather, I should say standard in the singular, because there is only one. UDP was defined in RFC 768, “User Datagram Protocol,” in 1980. This document is three pages in length, and no one has ever needed to revise it.

了解 UDP 简洁性的最佳方式是查看定义它的标准。或者更准确地说，我应该使用单数“标准”，因为它只有一个。UDP 定义于 1980 年发布的 RFC 768《User Datagram Protocol》中。这份文档只有三页长，而且从未有人需要修订过它。

UDP is a fast protocol specifically because it doesn’t have all the bells and whistles of TCP. This makes it unsuitable for use by many, if not most, typical networking applications. But for some applications, this speed is exactly what the applications want from a transport layer protocol, namely something that takes the applications’ data and quickly shuffles it down to the IP layer with minimal fuss. In choosing to use UDP, the application writer takes it upon himself to take care of issues such as reliability and retransmissions, if necessary. This can be a recipe for success or failure, depending on the application and how carefully the writer uses UDP.

UDP 之所以是一个快速的协议，正是因为它没有 TCP 那些繁杂的附加功能。这使得它不适合许多（如果不是大多数的话）典型的网络应用程序。但对于某些应用程序而言，这种速度恰恰是它们希望从传输层协议中获得的——即一种能够以最少的麻烦将应用数据迅速传递到 IP 层的机制。在选择使用 UDP 时，如有必要，应用程序编写者需要自行承担可靠性与重传等问题的处理。这既可能通往成功，也可能导致失败，具体取决于应用程序的性质以及编写者使用 UDP 的谨慎程度。

> **KEY CONCEPT / 核心概念**
>
> The User Datagram Protocol (UDP) was developed for use by application protocols that do not require reliability, acknowledgment, or flow control features at the transport layer. It is designed to be simple and fast. It provides only transport layer addressing (in the form of UDP ports), an optional checksum capability, and little else.
>
> 用户数据报协议（UDP）是为那些在传输层不需要可靠性、确认或流量控制功能的应用协议而开发的。它被设计得简单而快速，仅提供传输层寻址（以 UDP 端口的形式）、可选的校验和功能，以及几乎没有其他功能。

## UDP Operation / UDP 运行机制

UDP is so simple that I can’t say a great deal about how it works. It is designed to do as little as possible.

UDP 简单到我甚至没法对它的工作原理长篇大论。它的设计初衷就是尽可能少做事。

### What UDP Does / UDP 做什么

UDP’s only real task is to take data from higher-layer protocols and place it in UDP messages, which are then passed down to IP for transmission. The basic steps for transmission using UDP are as follows:

UDP 唯一真正的任务是从高层协议获取数据，将其放入 UDP 消息中，然后向下传递给 IP 进行传输。使用 UDP 进行传输的基本步骤如下：

1. **Higher-Layer Data Transfer** An application sends a message to the UDP software.
1. **高层数据传输**：应用程序向 UDP 软件发送一条消息。

2. **UDP Message Encapsulation** The higher-layer message is encapsulated into the Data field of a UDP message. The headers of the UDP message are filled in, including the Source Port field of the application that sent the data to UDP and the Destination Port field of the intended recipient. The checksum value may also be calculated.
2. **UDP 消息封装**：高层消息被封装到 UDP 消息的 Data（数据）字段中。UDP 消息首部被填充完毕，包括向 UDP 发送数据的应用程序的源端口（Source Port）字段和预期接收方的目的端口（Destination Port）字段。可能还会计算校验和值。

3. **Transfer Message to IP** The UDP message is passed to IP for transmission.
3. **将消息传递给 IP**：UDP 消息被传递给 IP 进行传输。

And that’s about it. Of course, when the destination device receives the message, this short procedure is reversed.

差不多就是这样。当然，当目的设备收到该消息时，这个简短的过程会反向执行。

### What UDP Does Not Do / UDP 不做什么

UDP is so simple that its operation is often described in terms of what it does not do, instead of what it does. As a transport protocol, UDP does not do the following:

UDP 非常简单，以至于人们经常通过描述它“不做什么”而不是“做什么”来解释它的运行机制。作为一个传输层协议，UDP 不执行以下操作：

- Establish connections before sending data. It just packages the data and sends it off.
- 在发送数据之前建立连接。它只是打包数据然后发送出去。

- Provide acknowledgments to show that data was received.
- 提供用于表明数据已被接收的确认机制。

- Provide any guarantees that its messages will arrive.
- 提供任何关于其消息一定能到达的保证。

- Detect lost messages and retransmit them.
- 检测丢失的消息并进行重传。

- Ensure that data is received in the same order that it was sent.
- 确保数据按照发送时的相同顺序被接收。

- Provide any mechanism to handle congestion or manage the flow of data between devices.
- 提供任何用于处理拥塞或管理设备间数据流的机制。

> **KEY CONCEPT / 核心概念**
>
> UDP is probably the simplest protocol in all of TCP/IP. It takes application layer data that has been passed to it, packages it in a simplified message format, and sends it to IP for transmission.
>
> UDP 可能是整个 TCP/IP 中最简单的协议。它接收传递给它的应用层数据，将其打包为简化的消息格式，然后发送给 IP 进行传输。

If these limitations sound similar the ones for IP, then you’re paying attention. UDP is basically IP with transport layer port addressing. (For this reason, UDP is sometimes called a wrapper protocol, since all it does is wrap application data in its simple message format and send it to IP.)

如果这些局限性听起来和 IP 的很相似，那说明你听得很认真。UDP 本质上就是加上了传输层端口寻址的 IP。（正因为如此，UDP 有时被称为包装协议，因为它所做的一切就是将应用数据包装在其简单的消息格式中，然后发送给 IP。）

However, despite the previous list, there are a couple of limited feedback and error-checking mechanisms that do exist within UDP. One is the optional checksum capability, which can allow for the detection of an error in transmission or the situation in which a UDP message is delivered to the wrong place (see the next section, “UDP Message Format” for details). The other is Internet Control Message Protocol (ICMP) error reporting (see Chapter 31). For example, if a UDP message is sent that contains a destination port number that the destination device does not recognize, the destination host will send an ICMP Destination Unreachable message back to the original source. Of course, ICMP exists for all IP errors of this sort, so I’m stretching a bit here.

不过，尽管有上述列表，UDP 中仍然存在几种有限的反馈和差错检查机制。一种是可选的校验和功能，它能够检测传输中的错误，或者检测 UDP 消息被投递到错误位置的情况（详情见下一节“UDP 消息格式”）。另一种是互联网控制消息协议（ICMP）错误报告（见第 31 章）。例如，如果发送了一条包含目的设备无法识别的目的端口号的 UDP 消息，目的主机就会向原始源地址发回一条 ICMP 目的不可达（Destination Unreachable）消息。当然，ICMP 本就是为所有此类 IP 错误而存在的，所以这里我多少有点勉强举例。

## UDP Message Format / UDP 消息格式

What’s the magic word when it comes to UDP? It’s simple. This is true of the operation of the protocol, and it is also true of the format used for UDP messages. Interestingly, however, there is one aspect of UDP that is not simple.

说到 UDP，最核心的关键词是什么？是“简单”。协议的运行如此，UDP 消息所用的格式也是如此。但有趣的是，UDP 有一个方面并不简单。

In keeping with the goal of efficiency, the UDP header is only 8 bytes in length. You can contrast this with the TCP header size of 20 bytes or more. Table 44-1 and Figure 44-1 show the format of UDP messages.

为了保持高效的目标，UDP 首部的长度只有 8 字节。你可以将其与 20 字节或更长的 TCP 首部大小作个对比。表 44-1 和图 44-1 展示了 UDP 消息的格式。

The UDP Checksum field is the one area where the protocol is a bit confusing. The concept of a checksum itself is nothing new; checksums are used widely in networking protocols to provide protection against errors. What’s a bit odd is this notion of computing the checksum over the regular datagram as well as a pseudo header. So instead of calculating the checksum over only the fields in the UDP datagram, the UDP software first constructs a fake additional header that contains the following fields:

UDP 的 Checksum（校验和）字段是该协议中唯一有点让人困惑的地方。校验和本身的概念并不新鲜；它在网络协议中被广泛用于提供差错保护。有点奇怪的是，除了常规数据报之外，还要在一个“伪首部（pseudo header）”上计算校验和。因此，UDP 软件并不是只对 UDP 数据报中的字段计算校验和，而是先构造一个包含以下字段的虚拟附加首部：

- IP Source Address field
- IP 源地址字段

- IP Destination Address field
- IP 目的地址字段

- IP Protocol field
- IP 协议字段

- UDP Length field
- UDP 长度字段

![Figure 44-1: UDP message format / 图 44-1：UDP 消息格式](images/fig_44_1.png)

![Table 44-1](images/table_44_1.png)

The UDP pseudo header format is illustrated in Figure 44-2.

UDP 伪首部格式如图 44-2 所示。

![Figure 44-2: UDP pseudo header format / 图 44-2：UDP 伪首部格式](images/fig_44_2.png)

The total length of this pseudo header is 11 bytes. It is padded to 12 bytes with a byte of zeros and then prepended to the real UDP message. The checksum is then computed over the combination of the pseudo header and the real UDP message, and the value is placed into the Checksum field. The pseudo header is used only for this calculation and is then discarded; it is not actually transmitted. The UDP software in the destination device creates the same pseudo header when calculating its checksum in order to compare it to the one transmitted in the UDP header.

这个伪首部的总长度为 11 字节。它用 1 字节的零填充至 12 字节，然后前置到真正的 UDP 消息之前。接着对伪首部与真实 UDP 消息的组合计算校验和，并将该值填入 Checksum 字段。伪首部仅用于此次计算，随后即被丢弃，并不会实际传输。目的设备上的 UDP 软件在计算校验和时会创建相同的伪首部，以便与 UDP 首部中传输过来的校验和进行比较。

Computing the checksum over the regular UDP fields protects the UDP message against bit errors. Adding the pseudo header allows the checksum to also protect the UDP message against other types of problems as well, most notably the accidental delivery of a message to the wrong destination. The checksum calculation in UDP, including the use of the pseudo header, is exactly the same as the method used in TCP (except that the Length field is different in TCP). See Chapter 48 for a full description of why the pseudo header is important, as well as some of the interesting implications of using IP fields in transport layer datagram calculations.

对常规 UDP 字段计算校验和可以保护 UDP 消息免受比特错误的影响。添加伪首部还能使校验和保护 UDP 消息免受其他类型问题的侵害，其中最显著的是消息意外投递到错误的目的地。UDP 中的校验和计算（包括伪首部的使用）与 TCP 中使用的方法完全相同（只是 TCP 中的 Length 字段有所不同）。关于伪首部为何重要，以及在传输层数据报计算中使用 IP 字段所带来的一些有趣影响，请参阅第 48 章的完整说明。

> **KEY CONCEPT / 核心概念**
>
> UDP packages application layer data into a very simple message format that includes only four header fields. One of these is an optional Checksum field. When the Checksum field is used, the checksum is computed over both the real header and a pseudo header of fields from the UDP and IP headers, in a manner that’s very similar to the way the TCP checksum is calculated.
>
> UDP 将应用层数据打包到一个非常简单的消息格式中，该格式仅包含四个首部字段。其中之一是可选的 Checksum（校验和）字段。使用 Checksum 字段时，校验和是针对真实首部以及来自 UDP 和 IP 首部的伪首部字段共同计算的，其方式与 TCP 校验和的计算非常相似。

Note that the use of the Checksum field is optional in UDP. If UDP doesn’t use the Checksum field, UDP sets it to a value of all zeros. This could potentially create confusion, however, since when UDP uses the checksum, the calculation can sometimes result in a value of zero. To avoid having the destination think that UDP didn’t use the checksum in this case, UDP instead represents this zero value as a value of all ones (65,535 decimal).

请注意，在 UDP 中 Checksum 字段的使用是可选的。如果 UDP 不使用 Checksum 字段，会将其设置为全零。然而，这可能会造成混淆，因为当 UDP 使用校验和时，计算结果有时也恰好可能为零。为了避免目的端在这种情况下误以为 UDP 没有使用校验和，UDP 会用全 1 的值（十进制 65,535）来表示这个零结果。

## UDP Common Applications and Server Port Assignments / UDP 常见应用程序与服务器端口分配

As you have seen, UDP contains very little functionality. With the exception of the important addressing capability that UDP ports represent, using UDP is very much like using IP. This means that UDP has most of the same disadvantages that IP has. It doesn’t establish a lasting connection between devices; it doesn’t acknowledge received data or retransmit lost messages; and it certainly isn’t concerned with obscurities such as flow control and congestion management.

正如你所看到的，UDP 包含的功能非常少。除了 UDP 端口所代表的重要寻址能力外，使用 UDP 在很大程度上就像直接使用 IP。这意味着 UDP 拥有与 IP 大体相同的缺点：它不会在设备之间建立持久连接；不会确认已收到的数据或重传丢失的消息；当然也完全不关心诸如流量控制和拥塞管理之类的复杂事务。

The absence of those features makes UDP simply unsuitable for the majority of classic networking applications. These applications usually need to establish a connection so that the two devices can exchange data. Many applications also must have the ability to occasionally, or even regularly, send very large amounts of data that must be received intact for it to be of value. For example, consider a message transfer protocol like the Hypertext Transfer Protocol (HTTP). If only part of a web page gets from a server back to a web browser, it’s useless. HTTP and other file and message transfer protocols like it need the capabilities of TCP.

缺乏这些功能使得 UDP 根本不适合大多数经典的联网应用程序。这些应用程序通常需要建立连接以便两台设备能够交换数据。许多应用程序还必须具备偶尔甚至定期发送大量数据的能力，而且这些数据必须完整接收才有价值。例如，考虑像超文本传输协议（HTTP）这样的消息传输协议。如果一个网页只有一部分从服务器传回 Web 浏览器，那它就毫无用处。HTTP 以及其他类似的文件和消息传输协议需要 TCP 所提供的功能。

### Why Some TCP/IP Applications Use UDP / 为什么某些 TCP/IP 应用程序使用 UDP

So what applications use UDP then? UDP’s classic limitation is that because it doesn’t provide reliability features, an application that uses UDP is responsible for those functions. In reality, if an application needs the features that TCP provides but not the ones that UDP provides, it’s inefficient to allow the application to implement those features, except in special cases. If the application needs what TCP provides, it should just use TCP! However, applications that only need some of what TCP implements are sometimes better off using UDP and implementing that limited set of functionality at the application level.

那么，哪些应用程序使用 UDP 呢？UDP 的典型局限性在于，由于它不提供可靠性功能，使用 UDP 的应用程序必须自行负责这些功能。实际上，如果一个应用程序需要 TCP 提供的功能而非 UDP 提供的特性，除非在特殊情况下，否则让应用程序自己实现这些功能是低效的。如果应用程序需要 TCP 提供的功能，它就应该直接使用 TCP！然而，对于那些只需要 TCP 所实现功能中的一小部分的应用程序而言，有时使用 UDP 并在应用层实现那组有限的功能反而更合适。

So, the applications that run over UDP are normally the ones that do not require all or even most of the features that TCP has. These applications can benefit from the increased efficiency that comes about from avoiding the setup and overhead associated with TCP. Applications usually (but not always) meet this description because the data they send falls into one of two categories:

因此，运行在 UDP 之上的应用程序通常是不需要 TCP 的全部甚至大部分功能的程序。这些应用程序可以从避免与 TCP 相关的连接建立和协议开销所带来的更高效率中受益。符合这一描述的应用程序通常（但并非总是）是因为它们发送的数据属于以下两类之一：

- **Data Where Performance Is More Important Than Completeness** The classic example of this category is a multimedia application. For streaming a video clip over the Internet, the most important feature is that the stream starts flowing quickly and keeps flowing. Human beings notice only significant disruptions in the flow of this type of information, so a few bytes of data missing due to a lost datagram is not a big problem. Furthermore, even if someone used TCP for something like this and noticed and retransmitted a lost datagram, it would be useless, because the lost datagram would belong to a part of the clip that is long past—and the time spent in that retransmission might make the current part of the clip arrive late. Clearly, UDP is best for this situation.
- **性能比完整性更重要的数据**：这一类别的典型例子是多媒体应用程序。在互联网上流式传输视频片段时，最重要的特性是视频流能够迅速开始播放并保持流畅。人类只会注意到这类信息流中的显著中断，因此由于数据报丢失而缺少几个字节的数据并不是大问题。此外，即使有人对此类应用使用 TCP，检测并重传丢失的数据报也是毫无用处的，因为丢失的数据报属于早已播放过去的片段——而且重传所花费的时间反而可能导致当前片段延迟到达。显然，UDP 最适合这种情况。

- **Data Exchanges That Are “Short and Sweet”** There are many TCP/IP applications in which the underlying protocol consists of only a very simple request/reply exchange. A client sends a short request message to a server, and a short reply message goes back from the server to the client. In this situation, there is no real need to set up a connection the way that TCP does. Also, if a client sends only one short message, a single IP datagram can carry the message. This means that there is no need to worry about data arriving out of order, flow control between the devices, and so forth. How about the loss of the request or the reply? These can be handled simply at the application level using timers. If a client sends a request and the server doesn’t get it, the server won’t reply, and the client will eventually send a replacement request. The same logic applies if the server sends a response that never arrives.
- **“简短而高效”的数据交换**：有许多 TCP/IP 应用程序，其底层协议仅包含非常简单的请求/回复交换。客户端向服务器发送一条简短的请求消息，服务器再向客户端返回一条简短的回复消息。在这种情况下，确实没有必要像 TCP 那样建立连接。而且，如果客户端只发送一条简短消息，单个 IP 数据报就可以承载它。这意味着无需担心数据乱序到达、设备间的流量控制等问题。那请求或回复丢失怎么办？这些可以在应用层简单地通过定时器来处理。如果客户端发送了请求但服务器没有收到，服务器就不会回复，客户端最终会重新发送一条替代请求。如果服务器发出的响应始终未到达，也适用相同的逻辑。

These are the most common cases where UDP is used, but there are other reasons. For example, if an application needs to multicast or broadcast data, it must use UDP, because TCP is supported only for unicast communication between two devices.

这些是使用 UDP 最常见的情况，但还有其他原因。例如，如果应用程序需要组播或广播数据，它必须使用 UDP，因为 TCP 仅支持两台设备之间的单播通信。

> **KEY CONCEPT / 核心概念**
>
> A protocol uses UDP instead of TCP in two situations. The first is when an application values timely delivery over reliable delivery, and when TCP’s retransmission of lost data would be of limited or even no value. The second is when a simple protocol can handle the potential loss of an IP datagram itself at the application layer using a timer/retransmit strategy, and when the other features of TCP are not required. Applications that require multicast or broadcast transmissions also use UDP, because TCP does not support those transmissions.
>
> 协议在两种情况下会使用 UDP 而非 TCP。第一种情况是应用程序看重及时交付胜过可靠交付，并且 TCP 对丢失数据的重传价值有限甚至毫无价值。第二种情况是简单协议能够在应用层通过定时器/重传策略自行处理潜在的 IP 数据报丢失，且不需要 TCP 的其他功能。需要组播或广播传输的应用程序也使用 UDP，因为 TCP 不支持这些传输方式。

Incidentally, I have read about problems that have occurred in the past in applications using UDP. Sometimes, programmers don’t realize how little UDP does, how it leaves the application responsible for handling all the potential vagaries of an internetworking environment. Someone writing a UDP-based application must always keep in mind that no one can make assumptions about how or even whether a destination will receive any message. Insufficient testing can lead to disaster in worst-case scenarios on a larger internetwork, especially the Internet.

顺便说一下，我曾经读到过过去使用 UDP 的应用程序所出现的一些问题。有时，程序员没有意识到 UDP 做的事情有多么少，以及它如何将处理互联网络环境中所有潜在变数的责任留给了应用程序。编写基于 UDP 的应用程序的人必须始终牢记：绝不能对目的地将如何接收消息、甚至是否会收到消息做出任何假设。测试不充分可能会在大型互联网络（尤其是互联网）的最坏情况下导致灾难性后果。

### Common UDP Applications and Server Port Use / 常见 UDP 应用程序与服务器端口使用

Table 44-2 shows some of the more interesting protocols that use UDP and the well-known and registered port numbers used for each one’s server processes. It also provides a very brief description of why these protocols use UDP instead of TCP.

表 44-2 列出了一些比较典型的使用 UDP 的协议，以及各自服务器进程所使用的知名端口号和注册端口号，并简要说明了这些协议为什么使用 UDP 而不是 TCP。

### Applications That Use Both UDP and TCP / 同时使用 UDP 和 TCP 的应用程序

There are some protocols that use both of the TCP/IP transport layer protocols. This is often the case either for utility protocols that are designed to accept connections using both transport layer protocols, or for applications that need the benefits of TCP in some cases but not others.

有些协议同时使用这两种 TCP/IP 传输层协议。这通常适用于两类情况：一是设计为同时接受两种传输层协议连接的工具类协议，二是在某些情况下需要 TCP 的优势而在其他情况下不需要的应用程序。

The classic example of the latter is the TCP/IP Domain Name System (DNS), which normally uses UDP port 53 for simple requests and replies, which are usually short. Larger messages requiring reliable delivery, such as zone transfers, use TCP port 53 instead. Note that in Table 44-2, I have omitted some of the less-significant protocols such as the ones used for diagnostic purposes (Echo, Discard, CharGen, and so on). For a full list of all common applications, see Chapter 43.

后者的典型例子是 TCP/IP 域名系统（DNS），它通常使用 UDP 端口 53 处理一般较短的简单请求和回复；而需要可靠交付的较大消息（例如区域传送）则改用 TCP 端口 53。请注意，在表 44-2 中，我省略了一些不太重要的协议，例如用于诊断目的的协议（Echo、Discard、CharGen 等）。有关所有常见应用程序的完整列表，请参阅第 43 章。

![Table 44-2](images/table_44_2.png)

# Chapter 45: TCP Overview, Functions, and Characteristics / 第 45 章：TCP 概述、功能与特性

As I mentioned in Chapter 42, the Transmission Control Protocol (TCP) is a critically important part of the TCP/IP protocol suite. It’s also a fairly complicated protocol, with a lot of important concepts and mechanisms that you need to understand. The old joke says the “best way to eat an elephant is one bite at a time.” Similarly here, you can best comprehend the operation of this complicated protocol by going slowly, starting with a high-level look at it, where it came from, and what it does.

正如我在第 42 章中提到的，传输控制协议（TCP）是 TCP/IP 协议族中至关重要的组成部分。它也是一个相当复杂的协议，包含许多你需要理解的重要概念和机制。老笑话说“吃大象的最好方法是一口一口吃”。同样在这里，要想最好地理解这个复杂协议的运作机制，你可以循序渐进，先从宏观上看看它是什么、它从何而来，以及它做什么。

In this chapter, I begin by introducing you to TCP. I first provide an overview and history of TCP and then describe the standards that define it. Then I illustrate what TCP actually does by listing its functions and explaining how TCP works by describing its most important characteristics. This will give you a feel for what TCP is all about, and it will set the stage for the more complex technical discussions in subsequent chapters.

在本章中，我将开始向你介绍 TCP。我首先提供 TCP 的概述和历史，然后描述定义它的标准。接着，我将通过列举其功能来说明 TCP 实际上做了什么，并通过描述其最重要的特性来解释 TCP 如何工作。这将让你对 TCP 有一个整体的把握，并为后续章节中更复杂的技术讨论做好铺垫。

## TCP Overview, History, and Standards / TCP 概述、历史与标准

Between them, layers 3 and 4 of the OSI Reference Model represent the interface between networking software (the applications that need to move data across networks) and networking hardware (the devices that carry the data over networks). Any protocol suite must have a protocol or set of protocols that handles these layer 3 and layer 4 functions.

OSI 参考模型的第 3 层和第 4 层共同构成了网络软件（需要跨网络传输数据的应用程序）与网络硬件（在网络上传输数据的设备）之间的接口。任何协议族都必须拥有一个或一组处理这些第 3 层和第 4 层功能的协议。

The TCP/IP protocol suite is named for the two main protocols that provide these capabilities. Both TCP and the Internet Protocol (IP) allow software to run on an internetwork. IP deals with internetwork datagram delivery and routing, while TCP handles connections and provides reliability. What’s interesting, however, is that in the early days of the protocol suite, there was, in fact, no TCP/IP at all.

TCP/IP 协议族正是以提供这些功能的两个主要协议命名的。TCP 和互联网协议（IP）共同使软件能够在互联网络上运行：IP 负责互联网络数据报的投递和路由，而 TCP 负责处理连接并提供可靠性。然而有趣的是，在该协议族的早期，实际上根本没有什么“TCP/IP”。

### TCP History / TCP 历史

Due to its prominent role in the history of networking, TCP is impossible to describe without going back to the early days of the protocol suite. In the early 1970s, what we know today as the global Internet was a small research internetwork called the ARPAnet, an acronym that came from the United States Defense Advanced Research Projects Agency (DARPA or ARPA). This network used a technology called the Network Control Protocol (NCP), which allowed hosts to connect to each other. NCP did approximately the same job that TCP and IP do together today.

由于 TCP 在网络历史上的突出地位，如果不追溯到该协议族的早期，就无法完整描述它。20 世纪 70 年代初，我们今天所知的全球互联网还是一个名为 ARPAnet 的小型研究互联网络，该缩略词源自美国国防高级研究计划局（DARPA 或 ARPA）。这个网络使用一种名为网络控制协议（NCP）的技术，使主机能够相互连接。NCP 所做的工作大致相当于今天 TCP 和 IP 共同承担的任务。

Due to limitations in NCP, development began on a new protocol that would be better suited to a growing internetwork. This new protocol, first formalized in RFC 675, was called the Internet Transmission Control Program (TCP). Like its predecessor NCP, TCP was responsible for basically everything that was needed to allow applications to run on an internetwork. Thus, TCP was at first both TCP and IP.

由于 NCP 的局限性，人们开始开发一种更适合不断发展的互联网络的新协议。这一新协议最初在 RFC 675 中正式确立，称为互联网传输控制程序（Internet Transmission Control Program，TCP）。与其前身 NCP 一样，TCP 基本上负责让应用程序在互联网络上运行所需的一切工作。因此，TCP 起初既是 TCP 又是 IP。

As I explain in detail in the description of the history of TCP/IP as a whole in Chapter 8, several years were spent adjusting and revising TCP, with version 2 of the protocol documented in 1977. While the functionality of TCP was steadily improved, there was a problem with the basic concept behind the protocol. Having TCP handle datagram transmissions, routing (layer 3 functions), and connections, reliability, and data-flow management (layer 4 functions) meant that TCP violated key concepts of protocol layering and modularity. TCP forced all applications to use the layer 4 functions in order to use the layer 3 functions. This made TCP inflexible and poorly suited to the needs of applications that required only the lower-level functions and not the higher-level ones.

正如我在第 8 章详细阐述 TCP/IP 整体历史时所说明的那样，此后几年人们不断对 TCP 进行调整和修订，并于 1977 年记录了该协议的第 2 版。尽管 TCP 的功能在稳步改进，但该协议背后的基本概念存在一个问题：让 TCP 同时处理数据报传输与路由（第 3 层功能）以及连接、可靠性与数据流管理（第 4 层功能），意味着 TCP 违背了协议分层和模块化的核心原则。TCP 强迫所有应用程序必须使用第 4 层功能才能使用第 3 层功能。这使得 TCP 缺乏灵活性，难以满足那些只需要低层功能而不需要高层功能的应用程序的需求。

As a result, the decision was made to split TCP into two: the layer 4 functions were retained, with TCP renamed the Transmission Control Protocol (as opposed to Transmission Control Program). The layer 3 functions became the Internet Protocol. This split was finalized in version 4 of TCP, and so the first IP was given “version 4” as well, for consistency. RFC 793, “Transmission Control Protocol,” published in September 1981, defined TCP version 4, and it is still the current version of the standard.

因此，人们决定将 TCP 一分为二：保留第 4 层功能，并将 TCP 更名为传输控制协议（Transmission Control Protocol，以区别于此前的“传输控制程序”）；第 3 层功能则独立出来成为互联网协议（IP）。这一拆分在 TCP 第 4 版中最终定型，为了保持一致，第一个 IP 版本也被称为“第 4 版”。1981 年 9 月发布的 RFC 793《Transmission Control Protocol》定义了 TCP 第 4 版，它至今仍是现行标准版本。

Even though it is more than 20 years old and is the first version most people have ever used, version 4 was the result of several years’ work and many earlier TCP versions tested on the early Internet. It is therefore a very mature protocol for its age. A precocious protocol, you might say. (To be fair, other standards have described many additional features and modifications to TCP, rather than upgrading the main document.)

尽管它已有 20 多年的历史，也是大多数人接触过的第一个版本，但第 4 版是数年工作以及许多早期 TCP 版本在早期互联网上反复测试的结晶。因此，就其“年龄”而言，它是一个非常成熟的协议。你甚至可以说它是个“早熟”的协议。（公平地说，其他标准已经为 TCP 描述了许多额外功能和修改，而不是直接升级这份主文档。）

### Overview of TCP Operation / TCP 运行概述

TCP is a full-featured transport layer protocol that provides all the functions that a typical application needs for the reliable transportation of data across an arbitrary internetwork. It provides transport layer addressing for application processes in the form of TCP ports and allows machines to use these ports in order to establish connections between them. Once the devices have connected to each other, they can pass data bidirectionally between them. Applications can send data to TCP as a simple stream of bytes, and TCP takes care of packaging and sending the data as segments that TCP packages into IP datagrams. The receiving device’s TCP implementation reverses the encapsulation process, passing up to the application the stream of data that the device originally sent.

TCP 是一个功能完备的传输层协议，它提供了典型应用程序在任意互联网络上可靠传输数据所需的全部功能。它以 TCP 端口的形式为应用进程提供传输层寻址，并允许机器使用这些端口在彼此之间建立连接。一旦设备相互连接，它们就可以在彼此之间双向传递数据。应用程序可以将数据作为简单的字节流发送给 TCP，由 TCP 负责将其打包并以段（segment）的形式发送，而这些段会被 TCP 封装进 IP 数据报中。接收设备的 TCP 实现会反向执行这一过程，将发送设备最初发送的数据流向上传递给应用程序。

TCP includes an extensive set of mechanisms. These mechanisms ensure that data gets from source to destination reliably, consistently, and in a timely fashion. The key to its operation in this regard is the sliding window acknowledgment system, which allows each device to keep track of the bytes of data it has sent and to confirm the receipt of data received from the other device in the connection. Unacknowledged data is eventually retransmitted automatically, and the parameters of the system can be adjusted to the needs of the devices and the connection. This same system also provides buffering and flow control capabilities between devices. These capabilities handle uneven data delivery rates and other problems.

TCP 包含一套广泛的机制，确保数据可靠、一致且及时地从源端到达目的端。在这方面，其运行的关键在于滑动窗口确认系统（sliding window acknowledgment system），它使每台设备能够跟踪自己已发送的数据字节，并确认从连接中另一台设备接收到的数据。未确认的数据最终会自动重传，而且系统的参数可以根据设备和连接的需要进行调整。同一套系统还提供设备间的缓冲和流量控制功能，用以处理不均匀的数据交付速率以及其他问题。

> **KEY CONCEPT / 核心概念**
>
> The primary transport layer protocol in the TCP/IP protocol suite is the Transmission Control Protocol (TCP). TCP is a connection-oriented, acknowledged, reliable, full-featured protocol designed to provide applications with a reliable way to send data using the unreliable Internet Protocol (IP). It allows applications to send bytes of data as a stream of bytes and automatically packages them into appropriately sized segments for transmission. It uses a special sliding window acknowledgment system to ensure that its recipient receives all data, handles necessary retransmissions, and provides flow control so that each device in a connection can manage the rate at which other devices send data to it.
>
> TCP/IP 协议族中的主要传输层协议是传输控制协议（TCP）。TCP 是一种面向连接、带确认、可靠且功能完备的协议，旨在为应用程序提供一种利用不可靠的互联网协议（IP）可靠发送数据的方式。它允许应用程序将数据字节作为字节流发送，并自动将其打包成适当大小的段进行传输。它使用特殊的滑动窗口确认系统来确保接收方收到所有数据，处理必要的重传，并提供流量控制，使连接中的每台设备都能管理其他设备向其发送数据的速率。

Because of TCP’s many capabilities, it’s likely that the protocol will satisfy just about any application that requires reliable, connection-oriented data delivery. A primary goal of TCP, reliable data delivery means that higher-layer applications don’t need to provide TCP’s common functions. Because the majority of conventional message-passing applications employ it, the TCP/IP transport protocol is the most widely used transport protocol.

由于 TCP 具备众多功能，它很可能能够满足几乎任何需要可靠、面向连接数据交付的应用程序的需求。可靠的数据交付是 TCP 的主要目标，这意味着高层应用程序不需要自己再去提供 TCP 的那些通用功能。由于大多数传统的消息传递应用程序都采用它，因此它是 TCP/IP 中使用最广泛的传输层协议。

### TCP Standards / TCP 标准

RFC 793 is the defining standard for TCP, but it doesn’t include all the details about how modern TCP operates. Several other standards include additional information about how the protocol works and describe enhancements to the basic TCP mechanisms that were developed over the years. Some of these are fairly esoteric, but they are useful for gaining a more complete understanding of TCP. I have listed some of them in Table 45-1.

RFC 793 是定义 TCP 的核心标准，但它并未包含现代 TCP 运行方式的所有细节。其他几份标准提供了有关该协议如何工作的补充信息，并描述了多年来对基本 TCP 机制所做的增强。其中一些相当深奥，但对于更全面地理解 TCP 非常有帮助。我在表 45-1 中列出了其中的一部分。

![Table 45-1](images/table_45_1.png)

There are hundreds of higher-layer application protocols that use TCP and whose defining standards therefore make at least glancing reference to it.

有数百个高层应用协议使用 TCP，因此定义它们的标准至少都会顺带提及它。

TCP is designed to use IP, since they were developed together and as you have seen, were even once part of the same specification. They were later split up in order to respect the principles of architectural layering. For this reason, TCP tries to make as few assumptions as possible regarding the underlying protocol over which it runs. It is not as strictly tied to the use of IP as you might imagine, and you can even adapt it for use over other network layer protocols. For our purposes, however, this should be considered mainly an interesting aside.

TCP 被设计为基于 IP 使用，因为它们是一起开发的，而且正如你所看到的，它们甚至曾经属于同一份规范。后来为了遵循体系结构分层的原则，它们才被拆分开来。正因为如此，TCP 尽量对其所运行的底层协议做出尽可能少的假设。它并没有你想象中那样死板地绑定在 IP 上，你甚至可以将其改造后运行在其他网络层协议之上。不过就本书的目的而言，这主要算是一个有趣的插曲。

## TCP Functions / TCP 功能

You have now seen where TCP comes from and the standards that describe it. As I said in the introduction to this chapter, TCP is a complicated protocol, so it will take some time to explain how it works. Here, I’ll describe what TCP does and what it doesn’t do.

现在你已经了解了 TCP 的起源以及描述它的标准。正如我在本章引言中所说，TCP 是一个复杂的协议，因此需要花些时间来解释它的工作原理。这里，我将描述 TCP 做什么以及它不做什么。

### Functions That TCP Performs / TCP 执行的功能

Despite the TCP’s complexity, I can simplify its basic operation by describing its primary functions. The following are what I believe to be the six main tasks that TCP performs:

尽管 TCP 非常复杂，我还是可以通过描述其主要功能来简化对它基本运行的理解。以下是我认为 TCP 执行的六项主要任务：

- **Addressing/Multiplexing** Many different applications use TCP for a transport protocol. Therefore, like its simpler sibling, the User Datagram Protocol (UDP), multiplexing the data that TCP receives from these different processes so that the data can be sent out using the underlying network layer protocol is an important job for TCP. At the same time, these higher-layer application processes are identified using TCP ports. Chapter 43 contains a great deal of detail about how this addressing works.
- **寻址/多路复用**：许多不同的应用程序使用 TCP 作为传输层协议。因此，就像它更简单的兄弟协议 UDP 一样，将从这些不同进程收到的数据进行多路复用以便通过底层网络层协议发送出去，是 TCP 的一项重要工作。同时，这些高层应用进程通过 TCP 端口进行标识。第 43 章详细介绍了这种寻址方式是如何工作的。

- **Establishing, Managing, and Terminating Connections** TCP provides a set of procedures that devices can follow in order to negotiate and establish a TCP connection over which data can travel. Once a connection is opened, TCP includes logic for managing the connection and handling problems that may result with the connection. When a device is finished with a TCP connection, a special process is followed to terminate it.
- **建立、管理和终止连接**：TCP 提供了一套流程，供设备遵循以协商并建立供数据传输的 TCP 连接。一旦连接打开，TCP 就包含用于管理连接以及处理连接中可能出现问题的逻辑。当设备用完某个 TCP 连接后，会遵循一个专门的过程来终止它。

- **Handling and Packaging Data** TCP defines a mechanism by which applications are able to send data to TCP from higher layers. This data is then packaged into messages that will be sent to the destination TCP software. The destination software unpackages the data and gives it to the application on the destination machine.
- **处理与打包数据**：TCP 定义了一种机制，使应用程序能够从高层将数据发送给 TCP。这些数据随后被打包成消息，发送给目的端的 TCP 软件。目的端软件解包数据，并将其交给目的机器上的应用程序。

- **Transferring Data** Conceptually, the TCP implementation on a transmitting device is responsible for the transfer of packaged data to the TCP process on the other device. Following the principle of layering, this transfer is done by having the TCP software on the sending machine pass the data packets to the underlying network layer protocol, which again normally means IP.
- **传输数据**：从概念上讲，发送设备上的 TCP 实现负责将打包好的数据传输给另一台设备上的 TCP 进程。遵循分层原则，这种传输是通过让发送机上的 TCP 软件将数据包传递给底层网络层协议（通常仍是指 IP）来完成的。

- **Providing Reliability and Transmission Quality Services** TCP includes a set of services and features that allows an application to consider the protocol a reliable means of sending of data. This means that normally a TCP application doesn’t need to worry about data being sent and never showing up or arriving in the wrong order. It also means that other common problems that might arise if IP were used directly are avoided.
- **提供可靠性与传输质量服务**：TCP 包含一组服务和功能，使应用程序能够将该协议视为一种可靠的数据发送手段。这意味着在正常情况下，TCP 应用程序无需担心发出的数据石沉大海或乱序到达。这也意味着可以避免直接使用 IP 时可能出现的其他常见问题。

- **Providing Flow Control and Congestion Avoidance Features** TCP allows the flow of data between two devices to be controlled and managed. It also includes features that deal with congestion that devices may experience during communication between each other.
- **提供流量控制与拥塞避免功能**：TCP 允许对两台设备之间的数据流进行控制和管理。它还包含用于处理设备在相互通信期间可能遇到的拥塞情况的功能。

### Functions That TCP Doesn’t Perform / TCP 不执行的功能

Clearly, TCP is responsible for a fairly significant number of key functions. The items listed in the preceding section may not seem that impressive, but this is just a high-level look at the protocol. When you look at these functions in detail, you will see that each one actually involves a rather significant amount of work for TCP to do.

显然，TCP 承担着相当多且至关重要的功能。上一节列出的条目乍看之下可能不那么令人印象深刻，但这只是对该协议的宏观概览。当你深入查看这些功能的细节时，就会发现每一项实际上都需要 TCP 完成相当可观的工作。

Conversely, sometimes TCP is described as doing everything an application needs in order to use an internetwork. However, the protocol doesn’t do everything. It has limitations and certain areas that its designers specifically did not address. The following are some of the notable functions that TCP does not perform:

反过来，有时人们又把 TCP 描述成无所不能，仿佛它包办了应用程序使用互联网络所需的一切。然而，该协议并非无所不能。它有自身的局限性，以及一些设计者明确选择不去处理的领域。以下是 TCP 不执行的一些值得注意的功能：

- **Specifying Application Use** TCP defines the transport protocol. It does not specifically describe how applications should use TCP. That is up to the application protocol.
- **规定应用程序的使用方式**：TCP 定义的是传输层协议，它并不具体规定应用程序应该如何使用 TCP。这由应用层协议决定。

- **Providing Security** TCP does not provide any mechanism for ensuring the authenticity or privacy of data that it transmits. If authenticity and privacy are important to applications, they must accomplish them using some other means, such as IPsec, for example.
- **提供安全性**：TCP 不提供任何用于确保其传输数据的真实性或隐私性的机制。如果真实性和隐私性对应用程序很重要，它们必须通过其他手段（例如 IPsec）来实现。

- **Maintaining Message Boundaries** TCP sends data as a continuous stream rather than discrete messages. It is up to the application to specify where one message ends and the next begins.
- **维护消息边界**：TCP 将数据作为连续的字节流而非离散的消息进行发送。必须由应用程序来指明一条消息在哪里结束、下一条消息在哪里开始。

- **Guaranteeing Communication** Wait a minute; isn’t TCP supposed to guarantee that data will get to its destination? Well, yes and no. TCP will detect unacknowledged transmissions and resend them if needed. However, if some sort of problem prevents reliable communication, all TCP can do is keep trying. It can’t make any guarantees, because there are too many things out of its control. Similarly, it can attempt to manage the flow of data, but it cannot resolve every problem.
- **保证通信一定成功**：等一下，TCP 不是应该保证数据能到达目的地吗？嗯，既是也不是。TCP 会检测未确认的传输，并在需要时重新发送。但是，如果存在某种阻止可靠通信的问题，TCP 所能做的也只是不断重试。它无法做出任何绝对保证，因为有太多事情超出了它的控制范围。同样，它可以尝试管理数据流，但无法解决所有问题。

This last point might seem a bit pedantic, but it is important to keep in mind, especially since many people tend to think of TCP as bulletproof. The overall success of communication depends entirely on the underlying internetwork and the networks that constitute it. A chain is as strong as its weakest link, and if there is a problem at the lower layers, nothing TCP can do will guarantee successful data transfer.

最后这一点听起来可能有点学究气，但牢记这一点非常重要，尤其是因为许多人往往把 TCP 想得无懈可击。通信的整体成功完全取决于底层互联网络及其所构成的各个网络。木桶的容量取决于最短的那块板，如果底层出了问题，TCP 做任何事都无法保证数据传输成功。

> **KEY CONCEPT / 核心概念**
>
> TCP provides reliable communication only by detecting failed transmissions and resending them. It cannot guarantee any particular transmission, because it relies on IP, which is unreliable. All it can do is keep trying if an initial delivery attempt fails.
>
> TCP 仅通过检测失败的传输并重新发送来提供可靠通信。它无法保证任何特定一次传输一定成功，因为它依赖的是不可靠的 IP。如果最初的交付尝试失败，它所能做的只是不断重试。

## TCP Characteristics / TCP 特性

In many ways, it is more interesting to look at how TCP does its job than the functions of the job. By examining the most important attributes of TCP and its operation, you can get a better handle on the way TCP works. You can also see the many ways that it contrasts with its simpler transport layer sibling, UDP.

在很多方面，探究 TCP 如何完成工作比仅仅罗列它有哪些功能更有意思。通过审视 TCP 及其运行过程中最重要的属性，你可以更好地掌握 TCP 的工作方式，也能清楚地看到它在许多方面与更简单的传输层兄弟协议 UDP 形成鲜明对比。

TCP has the following characteristics, which allow it to perform its functions:

TCP 具有以下特性，使其能够履行自身的功能：

- **Connection-Oriented** TCP requires that devices first establish a connection with each other before they send data. The connection creates the equivalent of a circuit between the units; it is analogous to a telephone call. A process of negotiation occurs, and that process establishes the connection, thereby ensuring that both devices agree on how they will exchange data.
- **面向连接**：TCP 要求设备在发送数据之前先彼此建立连接。该连接在两端之间创建了相当于一条电路的通道，类似于拨打电话。在建立连接时会进行一个协商过程，从而确保两台设备就如何交换数据达成一致。

- **Bidirectional** Once a connection is established, TCP devices send data bidirectionally. Both devices on the connection can send and receive, regardless of which one initiated the connection.
- **双向通信**：一旦建立连接，TCP 设备就会双向发送数据。无论最初是由哪一方发起的连接，连接两端的设备都可以同时发送和接收数据。

- **Multiply Connected and Endpoint Identified** The pair of sockets used by the two devices in the connection identifies the endpoints of the TCP connection. This identification method allows each device to have multiple connections opened, either to the same IP device or different IP devices, and to handle each connection independently without conflicts.
- **多重连接与端点标识**：连接中两台设备所使用的套接字（socket）对标识了 TCP 连接的两个端点。这种标识方法允许每台设备同时打开多个连接（无论是连接到同一台 IP 设备还是不同的 IP 设备），并独立处理每个连接而互不冲突。

- **Reliable** Communication using TCP is said to be reliable because TCP keeps track of data that has been sent and received to ensure that all the data gets to its destination. As you saw in the previous section earlier, TCP can’t really guarantee that data will always be received. However, it can guarantee that all data sent will be checked for reception, checked for data integrity, and then retransmitted when needed.
- **可靠性**：使用 TCP 进行的通信被称为可靠的，因为 TCP 会跟踪已发送和已接收的数据，以确保所有数据都能到达目的地。正如你在上一节中看到的，TCP 实际上无法保证数据总能被收到；但它能够保证对所有已发送的数据进行接收检查、数据完整性检查，并在需要时进行重传。

- **Acknowledged** A key to providing reliability is that TCP acknowledges all transmissions at the TCP layer. Furthermore, TCP cannot guarantee that the remote application will receive all such transmissions. The recipient must tell the sender, “Yes, I got that” for each piece of data transferred. This is in stark contrast to typical messaging protocols in which the sender never knows what happened to its transmission. As you will see, this acknowledgment is fundamental to the operation of TCP as a whole.
- **确认机制**：提供可靠性的一个关键在于 TCP 在 TCP 层对所有传输进行确认。此外，TCP 无法保证远端应用程序一定会收到所有此类传输，但接收方必须针对每一段传输的数据告诉发送方：“是的，我收到了。”这与典型的无确认消息协议（发送方永远不知道自己的传输结果如何）形成了鲜明对比。正如你将会看到的，这种确认机制是整个 TCP 运行的基础。

- **Stream-Oriented** Most lower-layer protocols are designed so that higher-layer protocols must send them data in blocks in order to use them. IP is the best example of this; you send it a message to be formatted and IP puts that message into a datagram. UDP works the same way. In contrast, TCP allows applications to send it a continuous stream of data for transmission. Applications don’t need to worry about dividing this stream into chunks for transmission; TCP does it.
- **面向字节流**：大多数底层协议的设计都要求高层协议以数据块的形式向其发送数据。IP 就是最好的例子：你交给它一条需要格式化的消息，IP 就将该消息放入一个数据报中。UDP 也是如此。相比之下，TCP 允许应用程序向其发送连续的数据流进行传输。应用程序无需担心如何将这个数据流切分成块来传输；这项工作由 TCP 完成。

- **Unstructured Data** An important consequence of TCP’s stream orientation is that there are no natural divisions between data elements in the application’s data stream. When multiple messages are sent over TCP, applications must provide a way of differentiating one message (data element, record, and so on) from the next.
- **非结构化数据**：TCP 面向字节流的一个重要后果是，应用程序的数据流中各数据元素之间没有天然的分隔。当通过 TCP 发送多条消息时，应用程序必须自行提供一种方法来区分一条消息（数据元素、记录等）与下一条消息。

- **Managed Data Flow** TCP does more than just package data and send it as fast as possible. A TCP connection is managed to ensure that data flows evenly and smoothly and that connection includes the ability to deal with problems that arise along the way.
- **受控的数据流**：TCP 做的不仅仅是打包数据并尽可能快地发送出去。TCP 会对连接进行管理，以确保数据均匀、平稳地流动，并且具备处理传输途中所出现问题的能力。

You’ll notice that I have not listed “slow” as one of TCP’s characteristics. It is true that applications use UDP for performance reasons when they don’t want to deal with the overhead that TCP incorporates for connections and reliability. That, however, should not lead you to conclude that TCP is glacially slow. It is in fact quite efficient—were it not, it’s unlikely that it would have ever achieved such widespread use.

你会注意到，我并没有把“慢”列为 TCP 的特性之一。诚然，当应用程序不想承受 TCP 为连接和可靠性引入的开销时，它们会出于性能原因使用 UDP。然而，这不应让你得出“TCP 慢如蜗牛”的结论。事实上它相当高效——如果不是这样，它也不可能获得如此广泛的应用。

> **KEY CONCEPT / 核心概念**
>
> To summarize TCP’s key characteristics, we can say that it is connection-oriented, bidirectional, multiply connected, reliable, acknowledged, stream-oriented, and flow-managed.
>
> 总结 TCP 的主要特性，可以说它是面向连接、双向通信、多重连接、可靠、带确认、面向字节流且流量受控的。

### The Robustness Principle / 健壮性原则

The TCP standard says that TCP follows the robustness principle, which is described in this way: “Be conservative in what you do; be liberal in what you accept from others.” This rule means that every TCP implementation tries to avoid doing anything that would cause a problem for another device’s TCP layer. At the same time, every TCP implementation is also trying to anticipate problems that another TCP may cause and attempting to deal with those problems gracefully.

TCP 标准指出，TCP 遵循健壮性原则（robustness principle），该原则的表述如下：“对自己做的事情要保守；对从他人那里接受的东西要宽容。”这条规则意味着，每个 TCP 实现都尽量避免做出任何可能导致另一台设备 TCP 层出现问题的行为。与此同时，每个 TCP 实现也都在设法预判另一个 TCP 可能引发的问题，并尝试优雅地处理这些问题。

This principle represents a “belt and suspenders” approach that helps provide extra protection against unusual conditions in TCP operation. In fact, this general principle is applied to many other protocols in the TCP/IP protocol suite, which is part of the reason why it has proven to be so capable over the years. The principle allows TCP and other protocols to deal with unanticipated problems that might show up in the difficult environment of a large internetwork such as the Internet.

这一原则体现了一种“双重保险”的做法，有助于为 TCP 运行中的异常情况提供额外保护。事实上，这一通用原则也应用于 TCP/IP 协议族中的许多其他协议，这也是该协议族多年来被证明如此强大的原因之一。它使 TCP 和其他协议能够妥善应对在大型互联网络（如互联网）的复杂环境中可能出现的各种意外问题。

# Chapter 46: Transmission Control Protocol (TCP) Fundamentals and General Operation / 第 46 章：传输控制协议（TCP）基础与常规运行

Many people have a difficult time understanding how the Transmission Control Protocol (TCP) works. After spending dozens of hours writing almost 100 pages on the protocol, I am quite sympathetic! I think a main reason for the difficulty is that many descriptions of the protocol leap too quickly from a brief introduction straight into the mind-boggling details of TCP’s operation. The problem is that TCP works in a very particular way. Its operation is built around a few very important fundamentals that you absolutely must understand before the details of TCP operation will make much sense.

许多人都很难理解传输控制协议（TCP）的工作原理。在花费数十小时写了将近 100 页关于该协议的内容后，我对此深有同感！我认为难理解的一个主要原因是，许多关于该协议的说明在做了简短介绍后，就过于仓促地直接跳入了 TCP 运行机制那些令人眼花缭乱的细节中。问题在于，TCP 的工作方式非常独特。它的运行建立在几个极为重要的基础概念之上，你必须先彻底理解这些基础，之后 TCP 的各种运行细节才能说得通。

In this chapter, I describe some of the key operating fundamentals of TCP. I begin with a discussion of how TCP handles data and introduce the concepts of streams, segments, and sequences. I then describe the very important TCP sliding window system, which is used for acknowledgment, reliability, and data flow control. I discuss how TCP uses ports and how it identifies connections. I also describe the most important applications that use TCP and what ports they use for server applications.

在本章中，我将介绍 TCP 的一些关键运行基础。首先，我讨论 TCP 如何处理数据，并引入流（stream）、报文段（segment）和序列（sequence）的概念。接着，我介绍非常重要的 TCP 滑动窗口系统，它用于确认、可靠性保障和数据流量控制。然后，我讨论 TCP 如何使用端口以及如何标识连接。最后，我还将介绍使用 TCP 的最重要的一些应用，以及它们的服务器进程所对应的端口号。

## TCP Data Handling and Processing / TCP 数据处理

One of the givens in the operation of most of the protocols you’ll find at upper layers in the OSI Reference Model is that the protocols are oriented around the use of messages. These messages are analogous to a written letter in an envelope that contains a specific piece of information. They are passed from higher layers down to lower ones, where they are encapsulated in the lower layers’ headers (like putting them in another envelope), and then passed down further until they are actually sent out at the physical layer.

在 OSI 参考模型的高层协议中，大多数协议的运行都有一个默认前提：它们是面向报文（message）的。这些报文类似于装在信封里的信件，信中承载着某条特定的信息。它们从高层逐级向下传递到低层，在每一层被封装进该层的头部（就像再套进另一个信封一样），然后继续向下传递，直到最终在物理层发送出去。

You can see a good example of this by looking at the User Datagram Protocol (UDP), TCP’s transport layer peer. To use UDP, an application passes it a distinct block of data that is usually fairly short. The block is packaged into a UDP message, then sent to the Internet Protocol (IP). IP packs the message into an IP datagram and eventually passes it to a layer 2 protocol such as Ethernet. There, IP places it into a frame and sends it to layer 1 for transmission.

看看 TCP 在传输层的“同行”——用户数据报协议（UDP），就能找到一个很好的例子。使用 UDP 时，应用程序会交给它一个独立的数据块（通常相当短）。这个数据块被打包成一个 UDP 报文，然后发送给网际协议（IP）。IP 将该报文装入一个 IP 数据报，并最终将其传递给第 2 层协议（例如以太网）。在第 2 层中，IP 数据报被放进一个帧（frame），随后送往第 1 层进行传输。

### Increasing the Flexibility of Application Data Handling: TCP’s Stream Orientation / 提高应用数据处理的灵活性：TCP 的面向流特性

The use of discrete messaging is pretty simple, and it obviously works well enough since most protocols make use of it. However, it is inherently limiting because it forces applications to create discrete blocks of data in order to communicate. There are many applications that need to send information continuously in a manner that doesn’t lend itself well to creating “chunks” of data. Others need to send data in chunks that are so large that applications could never send them as a single message at the lower layers.

使用离散报文的方式非常简单，而且由于大多数协议都采用这种方式，它显然足够实用。然而，这种方式天生存在局限性，因为它迫使应用程序必须创建离散的数据块才能进行通信。有许多应用程序需要连续不断地发送信息，这种场景并不适合把数据切分成一个个“块”；另一些应用程序需要发送的数据块非常大，大到根本无法在低层作为单个报文一次性发送出去。

To use a protocol like UDP, many applications would be forced to artificially divide their data into messages of a size that has no inherent meaning to them. This would immediately introduce new problems that would require more work for the application. The application would have to keep track of what data is in what message, and replace any data that was lost. It would need to ensure that the messages could be reassembled in the correct order, since IP might deliver them out of order. Of course, you could program applications to do this, but it would make little sense, because these functions are already ones that TCP is charged with handling.

如果要使用像 UDP 这样的协议，许多应用程序将被迫人为地将数据分割成对自身并无实际内在意义的固定大小的报文。这会立即带来新的问题，增加应用程序的工作量：应用程序必须跟踪哪个报文里装的是哪些数据，并补发丢失的数据；同时，由于 IP 可能会乱序投递报文，应用程序还必须确保能按正确顺序重新组装这些报文。当然，你完全可以编写程序让应用程序自己来做这些事，但这没什么意义，因为这些功能本来就应该由 TCP 来负责处理。

Instead, the TCP designers took the very smart approach of generalizing TCP so that it could accept application data of any size and structure without requiring the data to be in discrete pieces. More specifically, TCP treats data coming from an application as a stream—thus, the description of TCP as stream-oriented. Each application sends the data it wishes to transmit as a steady stream of octets (bytes). The application doesn’t need to carve the data into blocks or worry about how lengthy streams will get across the internetwork. It just “pumps bytes” to TCP.

相反，TCP 的设计者采取了非常聪明的做法：对 TCP 进行抽象泛化，使其能够接受任意大小和结构的应用数据，而不要求数据预先分成离散的块。更具体地说，TCP 将来自应用程序的数据视为一种“流”（stream）——因此称 TCP 是**面向流的**（stream-oriented）。每个应用程序都将要传输的数据作为源源不断的八位字节（octet，即字节）流发送给 TCP。应用程序无需将数据切分成块，也不必担心漫长的数据流如何跨越互联网络，它只需要不断向 TCP “泵送字节”即可。

### TCP Data Packaging: Segments / TCP 数据封装：报文段

TCP must take the bytes it gets from an application and send them using a network layer protocol, which is IP in this case. IP is a message-oriented protocol; it is not stream-oriented. Thus, we have simply “passed the buck” to TCP, which must take the stream from the application and divide it into discrete messages for IP. These messages are called TCP segments.

TCP 必须将从应用程序获得的字节通过网络层协议（在此处即 IP）发送出去。而 IP 是面向报文的协议，并非面向流。因此，我们实际上只是把切分数据的任务“甩给了” TCP，由 TCP 将来自应用程序的字节流划分为供 IP 传输的离散报文。这些报文称为 **TCP 报文段**（TCP segments）。

> **NOTE** Segment is one of the most confusing data structure names in the world of networking. From a dictionary definition standpoint, referring to a piece of a stream as a segment is sensible, but most people working with networks don’t think of a message as being a segment. In the industry, the term also refers to a length of cable or a part of a local area network (LAN), among other things, so watch out for that.
>
> **注意：** “报文段”（segment）是网络世界中最容易让人混淆的数据结构名称之一。从词典定义来看，把数据流中的一小段称为 segment 很有道理，但大多数从事网络工作的人并不会习惯把一个报文看作 segment。在业界，该术语还常用来指一段电缆或局域网（LAN）的一部分等含义，因此使用时请多加留意。

IP treats TCP segments like all other discrete messages for transmission. IP places them into IP datagrams and transmits them to the destination device. The recipient unpackages the segments and passes them to TCP, which converts them back to a byte stream in order to send them to the application. This process is illustrated in Figure 46-1.

IP 会像对待其他所有离散报文一样传输 TCP 报文段：它将报文段装入 IP 数据报并发送到目标设备。接收端解封装出报文段并交给 TCP，TCP 再将其还原为字节流，以便传递给应用程序。该过程如图 46-1 所示。

> **KEY CONCEPT** TCP is designed to have applications send data to it as a stream of bytes, rather than requiring fixed-size messages to be used. This provides maximum flexibility for a wide variety of uses, because applications don’t need to worry about data packaging and can send files or messages of any size. TCP takes care of packaging these bytes into messages called segments.
>
> **核心概念：** TCP 的设计允许应用程序以字节流的形式向其发送数据，而不要求使用固定大小的报文。这为各种不同的用途提供了最大的灵活性，因为应用程序无需担心数据打包问题，可以发送任意大小的文件或消息。TCP 会负责将这些字节打包成称为“报文段”（segments）的报文。

The TCP layer on a device accumulates data that it receives from the application process stream. On regular intervals, the TCP layer forms segments that it will transmit using IP. Two primary factors control the size of the segment. First, there is an overall limit to the size of a segment, chosen to prevent unnecessary fragmentation at the IP layer. A parameter called the maximum segment size (MSS) governs this size limit. The MSS is determined during connection establishment. Second, TCP is designed so that once a connection is set up, each of the devices tells the other how much data it is ready to accept at any given time. If the data is lower than the MSS value, the device must send a smaller segment. This is part of the sliding window system described a little later in this chapter.

设备上的 TCP 层会积攒从应用进程数据流中接收到的数据，并定期将这些数据封装成报文段，以便通过 IP 传输。控制报文段大小的主要因素有两个。第一，报文段存在一个总体长度上限，设置这一上限是为了防止在 IP 层发生不必要的分片（fragmentation）。该上限由称为**最大报文段长度**（maximum segment size，MSS）的参数控制，MSS 在建立连接时确定。第二，TCP 的设计使得连接建立后，通信双方都会告知对方自己在任意时刻准备接收多少数据；如果这个数值小于 MSS，发送端就必须发送更小的报文段。这属于本章稍后介绍的滑动窗口系统的一部分。

### TCP Data Identification: Sequence Numbers / TCP 数据标识：序列号

The fact that TCP treats data coming from an application as a stream of octets has a couple of very significant implications for the operation of the protocol. The first is related to data identification. Since TCP is reliable, it needs to keep track of all the data it receives from an application so it can make sure that the destination receives all the data. Furthermore, TCP must make sure that the destination receives the data in the order that the application sent it, and the destination must retransmit any lost data.

TCP 将来自应用程序的数据视为八位字节流这一事实，对协议的运行有着几个非常重要的影响。第一个影响与数据标识有关。由于 TCP 是可靠协议，它需要跟踪从应用程序收到的所有数据，以确保目标端接收到全部数据。此外，TCP 还必须保证目标端按照应用程序发送的顺序接收数据，并且丢失的数据能够得到重传。

If a device conveyed data to TCP in block-like messages, it would be fairly simple to keep track of the data by adding an identifier to each message. Because TCP is stream-oriented, however, that identification must be done for each byte of data! This may seem surprising, but it is actually what TCP does through the use of sequence numbers. Each byte of data is assigned a sequence number that is used to keep track of it through the process of transmission, reception, and acknowledgment (though in practice, blocks of many bytes are managed using the sequence numbers of bytes at the start and end of the block). These sequence numbers are used to ensure that the sending application transmits and reassembles the segmented data into the original stream of data. The sequence numbers are required to implement the sliding window system, which enables TCP to provide reliability and data flow control.

如果设备以块状报文的形式将数据交给 TCP，那么只需为每个报文添加一个标识符即可相当轻松地跟踪数据。然而，由于 TCP 是面向流的，这种标识必须针对**每一个字节**进行！这听起来或许令人惊讶，但 TCP 确实是通过使用**序列号**（sequence numbers）来做到这一点的。每个数据字节都会被分配一个序列号，用于在发送、接收和确认的全过程中对其进行跟踪（不过在实际实现中，包含多个字节的数据块是通过其起始字节和结束字节的序列号来管理的）。这些序列号用于确保发送端能够正确传输分段数据，并使接收端将其重组回原始的数据流。序列号也是实现滑动窗口系统的必要前提，而滑动窗口系统正是 TCP 提供可靠性和数据流量控制的基础。

![Figure 46-1: TCP data stream processing and segment packaging — TCP is different from most protocols because it does not require applications that use it to send data to it in messages. Once a TCP connection is set up, an application protocol can send TCP a steady stream of bytes that does not need to conform to any particular structure. TCP packages these bytes into segments that are sized based on a number of different parameters. These segments are passed to IP, where they are encapsulated into IP datagrams and transmitted. The receiving device reverses the process: Segments are removed from IP datagrams, and then the bytes are taken from the segments and passed up to the appropriate recipient application protocol as a byte stream. / 图 46-1：TCP 数据流处理与报文段封装——TCP 与大多数协议不同，它不要求上层应用以报文形式向其发送数据。一旦建立 TCP 连接，应用协议就可以向 TCP 发送连续的字节流，而无需符合任何特定结构。TCP 根据若干参数确定大小，将这些字节打包成报文段。这些报文段被传递给 IP，封装成 IP 数据报后进行传输。接收设备则执行相反的过程：从 IP 数据报中取出报文段，再从报文段中提取字节，并以字节流的形式向上传递给相应的接收端应用协议。](images/fig_46_1.png)

> **KEY CONCEPT** Since TCP works with individual bytes of data rather than discrete messages, it must use an identification scheme that works at the byte level to implement its data transmission and tracking system. This is accomplished by assigning a sequence number to each byte that TCP processes.
>
> **核心概念：** 由于 TCP 处理的是单个数据字节而非离散报文，它必须采用字节级的标识方案来实现其数据传输与跟踪系统。这是通过为 TCP 处理的每一个字节分配序列号来实现的。

### The Need for Application Data Delimiting / 应用数据定界的必要性

When TCP treats incoming data as a stream, the data the application using TCP receives is called unstructured. For transmission, a stream of data goes into TCP on the sending device, and on reception, a stream of data goes back to the application on the receiving device. Even though TCP breaks the stream into segments for transmission, these segments are TCP-level details that remain hidden from the application. When a device wants to send multiple pieces of data, TCP provides no mechanism for indicating where the dividing line is between the pieces, since TCP doesn’t examine the meaning of the data. The application must provide a means for doing this.

当 TCP 将传入数据视为流时，使用 TCP 的应用程序所接收到的数据被称为“非结构化的”（unstructured）。在发送端，数据流进入 TCP；在接收端，数据流又原样送回给应用程序。尽管 TCP 在传输时会把流拆分成报文段，但这些报文段属于 TCP 层的实现细节，对应用程序是隐藏的。当设备希望发送多条数据时，由于 TCP 不会检查数据的语义内容，因此它不提供任何机制来指示各条数据之间的分界线在哪里。应用程序必须自行提供实现数据定界的方法。

Consider, for example, an application that is sending database records. It needs to transmit record 579 from the Employees database table, followed by record 581 and record 611. It sends these records to TCP, which treats them all collectively as a stream of bytes. TCP will package these bytes into segments, but in a way that the application cannot predict. It is possible that each byte will end up in a different segment, but more likely that they will all be in one segment, or that part of each will end up in different segments, depending on their length. The records must have some sort of explicit markers so that the receiving device can tell where one record ends and the next starts.

举个例子，假设有一个正在发送数据库记录的应用程序，它需要依次传输 Employees（员工）数据库表中的记录 579、记录 581 和记录 611。它将这些记录发送给 TCP，而 TCP 会把它们统统看作一串字节流。TCP 会以应用程序无法预测的方式将这些字节打包成报文段：每个字节可能被分到不同的报文段中，但更有可能的是所有记录都装在一个报文段里，或者每条记录的一部分分别落在不同的报文段中（这取决于它们的长度）。因此，这些记录必须包含某种显式标记，以便接收设备能够分辨出一条记录在哪里结束、下一条记录又从哪里开始。

> **KEY CONCEPT** Since applications send data to TCP as a stream of bytes as opposed to prepackaged messages, each application must use its own scheme to determine where one application data element ends and the next begins.
>
> **核心概念：** 由于应用程序是以字节流而非预先打包好的报文形式向 TCP 发送数据的，因此每个应用程序都必须使用自己的方案来确定一个应用数据元素在哪里结束、下一个元素又从哪里开始。

## TCP Sliding Window Acknowledgment System / TCP 滑动窗口确认系统

What differentiates TCP from simpler transport protocols like UDP is the quality of the manner in which it sends data between devices. Rather than just sticking data in a message and saying, “off you go,” TCP carefully keeps track of the data it sends. This management of data is required to facilitate the following two key requirements of the protocol:

使 TCP 区别于 UDP 等较简单传输协议的地方，在于它在设备间发送数据的质量。TCP 不会只是把数据塞进报文里然后说一句“走你”，而是会仔细地跟踪自己所发送的数据。这种数据管理是为了满足该协议的以下两项关键要求：

**Reliability** Ensuring that data that is sent actually arrives at its destination, and if it doesn’t arrive, detecting this and resending it.

**可靠性（Reliability）** 确保发出的数据确实到达目的地；如果未能到达，则检测出这一情况并重新发送。

**Data Flow Control** Managing the rate at which data is sent so that it does not overwhelm the device that is receiving it.

**数据流量控制（Data Flow Control）** 管理数据发送的速率，以免接收设备因应接不暇而被数据淹没。

To accomplish these tasks, the entire operation of the protocol is oriented around something called the sliding window acknowledgment system. It is no exaggeration to say that comprehending how sliding windows work is critical to understanding just about everything else in TCP. It is also, unfortunately, a bit hard to follow if you try to grasp it all at once. I wanted to make sure that I explained the mechanism thoroughly without assuming that you already understood it. For this reason, I am going to start by explaining the concepts behind sliding windows, particularly how the technique works and why it is so powerful.

为了完成这两项任务，TCP 协议的整个运行机制都围绕着所谓的**滑动窗口确认系统**（sliding window acknowledgment system）展开。毫不夸张地说，理解滑动窗口的工作原理对于理解 TCP 中几乎所有其他内容都至关重要。遗憾的是，如果你想一口气全盘掌握它，会发现它有些难懂。我希望确保在解释这一机制时讲得足够透彻，而不是假设你已经懂得了它。因此，我将先从滑动窗口背后的基本概念入手，特别是讲解这项技术如何工作以及它为何如此强大。

### The Problem with Unreliable Protocols: Lack of Feedback / 不可靠协议的问题：缺乏反馈

A simple “send and forget” protocol like IP is unreliable and includes no flow control for one main reason: It is an open-loop system in which the transmitter receives no feedback from the recipient. (I am ignoring error reports using ICMP and the like for the purpose of this discussion.) A datagram is sent, and it may or may not get there, but the transmitter will never have any way of knowing because there is no mechanism for feedback. This concept is illustrated in Figure 46-2.

像 IP 这样简单的“发后不管”（send and forget）协议之所以不可靠且没有流量控制，主要原因只有一个：它是一个开环系统，发送端不会收到来自接收端的任何反馈。（为便于讨论，此处我暂不考虑 ICMP 之类的差错报告。）数据报发出去后，它可能到达目的地，也可能没有到达，但由于缺乏反馈机制，发送端永远无从得知。这一概念如图 46-2 所示。

![Figure 46-2: Operation of an unreliable protocol — In a system such as the one that IP uses, if a message gets to its destination, that’s great; otherwise, nobody will have a clue. Some external mechanism is needed to take care of the lost message, unless the protocol doesn’t really care whether a few bits and pieces are missing from its message stream. / 图 46-2：不可靠协议的运行方式——在 IP 所使用的这种系统中，如果报文到达了目的地，那当然很好；否则，谁都不会知道它丢了。除非协议根本不在乎报文流中少了几个零碎数据，否则就需要某种外部机制来处理丢失的报文。](images/fig_46_2.png)

### Providing Basic Reliability Using Positive Acknowledgment with Retransmission (PAR) / 使用带重传的肯定确认（PAR）提供基本可靠性

Basic reliability in a protocol running over an unreliable protocol like IP can be implemented by closing the loop so the recipient provides feedback to the sender. This is most easily done with a simple acknowledgment system. Device A sends a piece of data to Device B, which receives the data and sends back an acknowledgment saying, “Device A, I received your message.” Device A then knows its transmission was successful.

在运行于 IP 等不可靠协议之上的协议中，可以通过闭合环路——即让接收端向发送端提供反馈——来实现基本的可靠性。最简单的实现方式是采用确认系统：设备 A 向设备 B 发送一条数据，设备 B 收到后发回一条确认（acknowledgment），表示“设备 A，我已收到你的报文。”这样，设备 A 就知道本次传输成功了。

But since IP is unreliable, that message may in fact never get to where it is going. Device A will sit and wait for the acknowledgment and never receive it. Conversely, it is also possible that Device B gets the message from Device A, but the acknowledgment itself vanishes somehow. In either case, we don’t want Device A to sit forever waiting for an acknowledgment that is never going to arrive.

然而，由于 IP 本身是不可靠的，那条报文可能根本无法到达目的地，设备 A 就会一直傻等，永远也收不到确认。反过来，也有可能设备 B 收到了来自设备 A 的报文，但确认报文自身却在途中莫名丢失了。无论哪种情况，我们都不希望设备 A 无休止地等待一个永远不会到来的确认。

To prevent this from happening, Device A starts a timer when it first sends the message to Device B, which allows sufficient time for the message to get to Device B and for the acknowledgment to travel back, plus some reasonable time to allow for possible delays. If the timer expires before the acknowledgment is received, Device A assumes that there was a problem and retransmits its original message. Since this method involves positive acknowledgments (“Yes, I got your message”) and a facility for retransmission when needed, it is commonly called positive acknowledgment with retransmission (PAR), as shown in Figure 46-3.

为了防止这种情况发生，设备 A 在首次向设备 B 发送报文时会启动一个计时器，留出足够的时间让报文到达设备 B 以及让确认返回，并加上一段合理的余量以应对可能出现的延迟。如果在收到确认之前计时器就已超时，设备 A 就假定传输出现了问题，并重新发送原始报文。由于这种方法结合了肯定确认（“是的，我收到了你的报文”）和按需重传机制，它通常被称为**带重传的肯定确认**（positive acknowledgment with retransmission，PAR），如图 46-3 所示。

![Figure 46-3: Basic reliability: positive acknowledgment with retransmission (PAR) — This diagram shows one of the most common and simple techniques for ensuring reliability. Each time Device A sends a message, it starts a timer. Device B sends an acknowledgment back to Device A when it receives a message, so that Device A knows that it successfully transmitted the message. If a message is lost, the timer goes off, and Device A retransmits the data. Note that only one message can be outstanding at any time, making this system rather slow. / 图 46-3：基本可靠性：带重传的肯定确认（PAR）——此图展示了确保可靠性的最常见、最简单的技术之一。每当设备 A 发送一条报文时，都会启动一个计时器。设备 B 收到报文后会向设备 A 发回确认，使设备 A 知道传输成功。如果报文丢失，计时器超时，设备 A 便重传数据。请注意，在任意时刻只能有一条未确认的报文，这使得该系统相当缓慢。](images/fig_46_3.png)

> **KEY CONCEPT** A basic technique for ensuring reliability in communications uses a rule that requires a device to send back an acknowledgment each time it successfully receives a transmission. If a device doesn’t acknowledge the transmission after a period of time, its sender retransmits the acknowledgment. This system is called positive acknowledgment with retransmission (PAR). One drawback with this basic scheme is that the transmitter cannot send a second message until after the first device has acknowledged the first.
>
> **核心概念：** 确保通信可靠性的一种基本技术采用如下规则：要求设备每次成功接收传输后都发回一条确认。如果经过一段时间仍未收到确认，发送方就重传该数据（译注：原文此处笔误为 “retransmits the acknowledgment”，实指重传原数据报文）。这一系统称为带重传的肯定确认（PAR）。这种基本方案的一个缺点是：在接收设备确认第一条报文之前，发送端无法发送第二条报文。

PAR is a technique that is used widely in networking and communications for protocols that exchange relatively small amounts of data, or protocols that exchange data infrequently. The basic method is functional, but it is not well suited to a protocol like TCP. One main reason is that it is inefficient. Device A sends a message, and then waits for the acknowledgment. Device A cannot send another message to Device B until it hears that Device B received its original message, which is very wasteful and would make the protocol extremely slow.

PAR 是一种在网络与通信领域广泛用于交换数据量相对较小或交换频率较低的协议的技术。这一基本方法虽能工作，但并不适合像 TCP 这样的协议。一个主要原因是它效率低下：设备 A 发完一条报文后就得等待确认，在得知设备 B 已收到原始报文之前，无法再向设备 B 发送下一条报文，这非常浪费资源，会导致协议运行极其缓慢。

### Improving PAR / 改进 PAR

The first improvement we can make to the PAR system is to provide some means of identification to the messages that were sent, as well as the acknowledgments. For example, we could put a message ID field in the message header. The device sending the message would uniquely identify it, and the recipient would use this identifier in the acknowledgment. For example, Device A might send a piece of data in a message with the message ID 1. Device B would receive the message and then send its own message back to Device A, saying “Device A, I received your message 1.”

我们可以对 PAR 系统做的第一项改进，是为已发送的报文以及确认报文提供某种标识手段。例如，可以在报文头部中加入一个报文 ID（message ID）字段。发送设备为每条报文分配唯一标识，接收端则在确认报文中使用该标识。例如，设备 A 可以在一条 ID 为 1 的报文中发送数据；设备 B 收到后，会向设备 A 发回自己的报文，表示“设备 A，我已收到你的 1 号报文。”

The advantage of this system is that Device A can send multiple messages at once. It must keep track of each one that it sends, and whether or not Device B sent an acknowledgment. Each device also requires a separate timer, but that’s not a big problem.

这个系统的优点在于，设备 A 可以一次发送多条报文。它必须跟踪发出的每一条报文，以及设备 B 是否已对其发送确认。每条报文还需要一个单独的计时器，但这并不是什么大问题。

Of course, we also need to consider this exchange from the standpoint of Device B. Before, Device B had to deal with only one message at a time from Device A. Now it may have several show up all at once. What if it is already busy with transmissions from another device (or ten)? We need some mechanism that lets Device B say, “I am only willing to handle the following number of messages from you at a time.” We could do that by having the acknowledgment message contain a field, such as send limit, which specifies the maximum number of unacknowledged messages Device A was allowed to have in transit to Device B at one time.

当然，我们还需要从设备 B 的角度来考虑这种交互。以前，设备 B 每次只需处理来自设备 A 的一条报文；现在则可能同时收到好几条。如果它正忙着处理来自另一台（或十台）设备的传输怎么办？我们需要某种机制，让设备 B 能够说：“我一次只愿意处理来自你的这么多条报文。”为此，我们可以在确认报文中包含一个字段，例如“发送上限”（send limit），用来指定设备 A 在同一时刻允许有多少条未确认的报文正在发往设备 B 的途中。

Device A would use this send limit field to restrict the rate at which it sent messages to Device B. Device B could adjust this field depending on its current load and other factors to maximize performance in its discussions with Device A. This enhanced system would thus provide reliability, efficiency, and basic data flow control, as illustrated in Figure 46-4.

设备 A 会利用这个“发送上限”字段来限制向设备 B 发送报文的速率。设备 B 则可以根据当前的负载及其他因素动态调整该字段，从而在与设备 A 的通信中实现性能最大化。因此，这个增强系统能够同时提供可靠性、高效率和基本的数据流量控制，如图 46-4 所示。

> **KEY CONCEPT** The basic PAR reliability scheme can be enhanced by identifying each message to be sent, so multiple messages can be in transit at once. The use of a send limit allows the mechanism to also provide flow control capabilities, by allowing each device to control the rate at which other devices send data to it.
>
> **核心概念：** 通过为每条待发送的报文加上标识，使多条报文能够同时处于传输途中，可以增强基本的 PAR 可靠性方案。此外，使用“发送上限”还可以使该机制具备流量控制能力，让每台设备都能控制其他设备向自己发送数据的速率。

### TCP’s Stream-Oriented Sliding Window Acknowledgment System / TCP 面向流的滑动窗口确认系统

So does TCP use this variation on PAR? Of course not! That would be too simple. Conceptually, the TCP sliding window system is very similar to this method, which is why it is important that you understand it. However, it requires some adjustment. The main reason has to do with the way TCP handles data: the matter of stream orientation compared to message orientation discussed earlier in this chapter. The technique I have outlined involves explicit acknowledgments and (if necessary) retransmissions for messages. Thus, it would work well for a protocol that exchanged reasonably large messages on a fairly infrequent basis.

那么，TCP 使用的就是 PAR 的这个变体吗？当然不是！那也太简单了。从概念上讲，TCP 的滑动窗口系统与这种方法非常相似——这也是为什么你必须先理解它——但它还需要做一些调整。主要原因与 TCP 处理数据的方式有关：即本章前面讨论过的“面向流”与“面向报文”的区别。我刚才概述的技术涉及针对每条报文的显式确认及（必要时的）重传，因此它非常适合那些不太频繁地交换中等大小报文的协议。

TCP, on the other hand, deals with individual bytes of data as a stream. Transmitting each byte one at a time and acknowledging each one at a time would quite obviously be absurd. It would require too much work, and even with overlapped transmissions (that is, not waiting for an acknowledgment before sending the next piece of data), the result would be horribly slow.

另一方面，TCP 是将单个数据字节作为流来处理的。一次只发送一个字节并逐个确认，显然是荒谬的。这样做开销太大，而且即使采用重叠传输（即在发送下一段数据前不等待确认），结果也会慢得可怕。

![Figure 46-4: Enhanced PAR — This diagram shows two enhancements to the basic PAR scheme from Figure 46-3. First, each message now has an identification number; each can be acknowledged individually, so more than one message can be in transit at a given time. Second, Device B regularly communicates to Device A a send limit parameter, which restricts the number of messages Device A can have outstanding at once. Device B can adjust this parameter to control the flow of data from Device A. / 图 46-4：增强型 PAR——此图展示了对图 46-3 中基本 PAR 方案的两项增强。第一，每条报文现在都有一个标识号，每条报文都可以单独确认，因此同一时刻可以有多条报文在传输途中。第二，设备 B 定期向设备 A 通知一个“发送上限”参数，用于限制设备 A 同时可以拥有的未确认报文数量。设备 B 可以调整该参数来控制来自设备 A 的数据流量。](images/fig_46_4.png)

This slowness is why TCP does not send bytes individually but divides them into segments. All of the bytes in a segment are sent together and received together, and thus acknowledged together. TCP uses a variation on the method I described earlier, in which the sequence numbers I discussed earlier identify the data sent and acknowledged. Instead of acknowledging the use of something like a message ID field, we acknowledge data using the sequence number of the last byte of data in the segment. Thus, we are dealing with a range of bytes in each case, and the range represents the sequence numbers of all the bytes in the segment.

正是因为这种低效率，TCP 不会逐个发送字节，而是把它们划分为报文段。一个报文段中的所有字节被一起发送、一起接收，因而也一起确认。TCP 使用了我前面所述方法的一个变体，利用先前讨论过的序列号来标识所发送和确认的数据。我们不再使用类似报文 ID 字段的东西来确认，而是使用报文段中最后一个数据字节的序列号来确认数据。因此，在每种情况下，我们处理的都是一段字节范围，该范围代表了报文段中所有字节的序列号。

### Conceptual Division of TCP Transmission Stream into Categories / TCP 发送流的概念性分类

Imagine a newly established TCP connection between Device A and Device B. Device A has a long stream of bytes that it will transmit, but Device B can’t accept them all at once, so it limits Device A to sending a particular number of bytes at once in segments, until the bytes in the segments already sent have been acknowledged. Then Device A is allowed to send more bytes. Each device keeps track of which bytes have been sent and which have not, and which have been acknowledged.

想象一下设备 A 和设备 B 之间刚建立了一条 TCP 连接。设备 A 有一长串字节需要传输，但设备 B 无法一次性全部接收，因此它限制设备 A 一次只能通过报文段发送特定数量的字节，直到已发送报文段中的字节获得确认后，设备 A 才被允许发送更多字节。每台设备都会跟踪哪些字节已经发送、哪些尚未发送，以及哪些已经得到确认。

At any point in time, we can take a “snapshot” of the process. If we do, we can conceptually divide the bytes that the sending TCP has in its buffer into the following four categories, and view them as a timeline (see Figure 46-5):

在任意时刻，我们都可以为这个过程拍一张“快照”。这样做的话，我们可以从概念上将发送端 TCP 缓冲区中的字节划分为以下四个类别，并将它们视作一条时间线（见图 46-5）：

1. **Bytes Sent and Acknowledged** The earliest bytes in the stream will have been sent and acknowledged. These bytes are basically viewed from the standpoint of the device sending data. In the example in Figure 46-5, 31 bytes of data have already been sent and acknowledged. These would fall into category 1.

   **已发送并已确认的字节** 流中最先的那些字节已经被发送并得到了确认。这些字节基本上是从发送数据的设备的角度来看的。在图 46-5 的示例中，已经有 31 个字节的数据被发送并确认，它们属于类别 1。

2. **Bytes Sent but Not Yet Acknowledged** These are the bytes that the device has sent but for which it has not yet received an acknowledgment. The sender cannot consider these handled until they are acknowledged. In Figure 46-5, there are 14 bytes here, in category 2.

   **已发送但尚未确认的字节** 这些是设备已经发出、但尚未收到确认的字节。在它们得到确认之前，发送端不能认为它们已处理完毕。在图 46-5 中，类别 2 里有 14 个字节。

3. **Bytes Not Yet Sent for Which Recipient Is Ready** These are bytes that the device has not sent, but which the recipient has room for based on its most recent communication to the sender regarding how many bytes it is willing to handle at once. The sender will try to send these immediately (subject to certain algorithmic restrictions that you’ll explore later). In Figure 46-5, there are 6 bytes in category 3.

   **尚未发送但接收端已准备好接收的字节** 这些是设备尚未发送，但根据接收端最近一次告知发送端的“一次愿意处理的字节数”，接收端仍有空间容纳的字节。发送端会尝试立即发送这些字节（受限于稍后将探讨的某些算法约束）。在图 46-5 中，类别 3 里有 6 个字节。

4. **Bytes Not Yet Sent for Which Recipient Is Not Ready** These are the bytes further down the stream, which the sender is not yet allowed to send because the receiver is not ready. In Figure 46-5, there are 44 bytes in category 4.

   **尚未发送且接收端尚未准备好接收的字节** 这些是字节流中更靠后的字节，由于接收端尚未做好准备，目前还不允许发送端发送。在图 46-5 中，类别 4 里有 44 个字节。

![Figure 46-5: Conceptual division of TCP transmission stream into categories / 图 46-5：TCP 发送流的概念性分类](images/fig_46_5.png)

> **NOTE** I am using very small numbers here to keep the example simple and to make the diagrams a bit easier to construct! TCP does not normally send tiny numbers of bytes around for efficiency reasons.
>
> **注意：** 我在这里使用了非常小的数字，以使示例保持简单并方便绘制图表！出于效率考虑，TCP 通常不会每次只发送这么少的字节。

The receiving device uses a similar system in order to differentiate between data received and acknowledged, data not yet received but ready to receive, and data not yet received and not yet ready to be received. In fact, both devices maintain a separate set of variables to keep track of the categories into which bytes fall in the stream they are sending, as well as the stream they are receiving. This is explored further in Chapter 48’s section named “TCP Sliding Window Data Transfer and Acknowledgment Mechanics,” which describes the detailed sliding window data transfer procedure.

接收设备使用类似的系统来区分“已接收并已确认的数据”、“尚未接收但准备接收的数据”以及“尚未接收且尚未准备接收的数据”。事实上，两台设备都会维护一组独立的变量，分别跟踪自己所发送的数据流和所接收的数据流中各个字节所属的类别。第 48 章“TCP 滑动窗口数据传输与确认机制”一节对此有更深入的探讨，其中描述了详细的滑动窗口数据传输流程。

> **KEY CONCEPT** The TCP sliding window system is a variation on the enhanced PAR system, with changes made to support TCP’s stream orientation. Each device keeps track of the status of the byte stream that it needs to transmit. The device keeps track by dividing the byte streams into four conceptual categories: bytes sent and acknowledged, bytes sent but not yet acknowledged, bytes not yet sent but that can be sent immediately, and bytes not yet sent that cannot be sent until the recipient signals that it is ready for them.
>
> **核心概念：** TCP 滑动窗口系统是增强型 PAR 系统的一个变体，它针对 TCP 的面向流特性做了相应调整。每台设备都会跟踪自己需要传输的字节流的状态，具体方式是将字节流划分为四个概念性类别：已发送并已确认的字节、已发送但尚未确认的字节、尚未发送但可立即发送的字节，以及尚未发送且在接收端发出准备就绪信号前不能发送的字节。

### Sequence Number Assignment and Synchronization / 序列号分配与同步

The sender and receiver must agree on the sequence numbers that they will assign to the bytes in the stream. This is called synchronization and is done when the TCP connection is established. For simplicity, let’s assume that the first byte was sent with sequence number 1 (this is not normally the case). Thus, in the example shown in Figure 46-5, the byte ranges for the four categories are as follows:

发送端和接收端必须就分配给流中各字节的序列号达成一致。这称为**同步**（synchronization），在建立 TCP 连接时完成。为了简单起见，我们假设第一个发送的字节的序列号为 1（实际情况通常并非如此）。因此，在图 46-5 所示的示例中，这四个类别对应的字节范围如下：

1. The bytes sent and acknowledged are bytes 1 to 31.

   已发送并已确认的字节是第 1 到第 31 字节。

2. The bytes sent but not yet acknowledged are bytes 32 to 45.

   已发送但尚未确认的字节是第 32 到第 45 字节。

3. The bytes not yet sent for which the recipient is ready are bytes 46 to 51.

   尚未发送但接收端已准备好接收的字节是第 46 到第 51 字节。

4. The bytes not yet sent for which the recipient is not ready are bytes 52 to 95.

   尚未发送且接收端尚未准备好接收的字节是第 52 到第 95 字节。

### The Send Window and Usable Window / 发送窗口与可用窗口

The key to the operation of the entire process is the number of bytes that the recipient is allowing the transmitter to have unacknowledged at one time. This is called the send window, or often, just the window. The window is what determines how many bytes the sender is allowed to transmit, and is equal to the sum of the number of bytes in category 2 and category 3. Thus, the dividing line between the last two categories (bytes not sent that the recipient is ready for and bytes the recipient is not ready for) is determined by adding the window to the byte number of the first unacknowledged byte in the stream. In the example shown in Figure 46-5, the first unacknowledged byte is 32. The total window size is 20.

整个过程运行的关键，在于接收端允许发送端在同一时刻拥有的未确认字节数。这称为**发送窗口**（send window），或者通常简称为**窗口**（window）。窗口决定了发送端被允许传输多少字节，其大小等于类别 2 与类别 3 中字节数之和。因此，最后两个类别（接收端已准备好接收的未发送字节与接收端尚未准备好的未发送字节）之间的分界线，是由流中第一个未确认字节的编号加上窗口大小来决定的。在图 46-5 所示的示例中，第一个未确认字节是 32，总窗口大小为 20。

The term usable window is defined as the amount of data the transmitter is still allowed to send given the amount of data that is outstanding. It is thus exactly equal to the size of category 3. You may also commonly hear the edges of the window mentioned. The left edge marks the first byte in the window (byte 32). The right edge marks the last byte in the window (byte 51). See Figure 46-6 for an illustration of these concepts.

**可用窗口**（usable window）是指在当前已有未确认数据的情况下，发送端仍然被允许发送的数据量，因此它正好等于类别 3 的大小。你可能也经常听到人们提及窗口的“边缘”：左边缘（left edge）标记窗口中的第一个字节（第 32 字节），右边缘（right edge）标记窗口中的最后一个字节（第 51 字节）。这些概念的图示见图 46-6。

> **KEY CONCEPT** The send window is the key to the entire TCP sliding window system. It represents the maximum number of unacknowledged bytes that a device is allowed to have outstanding at one time. The usable window is the amount of the send window that the sender is still allowed to send at any point in time; it is equal to the size of the send window less the number of unacknowledged bytes already transmitted.
>
> **核心概念：** 发送窗口是整个 TCP 滑动窗口系统的关键。它表示设备在同一时刻允许存在的未确认字节的最大数量。可用窗口则是发送窗口中发送端在任意时刻仍被允许发送的数据量，它等于发送窗口的大小减去已经传输但尚未确认的字节数。

![Figure 46-6: TCP transmission stream categories and send window terminology — This diagram shows the same categories as the ones in Figure 46-5, except that it shows the send window as well. The black box is the overall send window (categories 2 and 3 combined); the light gray box represents the bytes already sent (category 2), and the dark gray box is the usable window (category 3). / 图 46-6：TCP 发送流类别与发送窗口术语——此图展示了与图 46-5 相同的类别，只是额外标出了发送窗口。黑框代表整体发送窗口（类别 2 与类别 3 之和）；浅灰框代表已发送的字节（类别 2）；深灰框则是可用窗口（类别 3）。](images/fig_46_6.png)

### Changes to TCP Categories and Window Sizes After Sending Bytes in the Usable Window / 发送可用窗口中的字节后 TCP 类别与窗口大小的变化

Now let’s suppose that in the example shown in Figure 46-6 there is nothing stopping the sender from immediately transmitting the 6 bytes in category 3 (the usable window). When the sender transmits them, the 6 bytes will shift from category 3 to category 2. The byte ranges will now be as follows (see Figure 46-7):

现在假设在图 46-6 所示的示例中，没有任何因素阻碍发送端立即传输类别 3（可用窗口）中的这 6 个字节。当发送端发出它们时，这 6 个字节会从类别 3 转移到类别 2。此时各字节范围变为（见图 46-7）：

1. The bytes sent and acknowledged are bytes 1 to 31.

   已发送并已确认的字节是第 1 到第 31 字节。

2. The bytes sent but not yet acknowledged are bytes 32 to 51.

   已发送但尚未确认的字节是第 32 到第 51 字节。

3. The bytes not yet sent for which the recipient is ready are none.

   尚未发送但接收端已准备好接收的字节：无。

4. The bytes not yet sent for which the recipient is not ready are bytes 52 to 95.

   尚未发送且接收端尚未准备好接收的字节是第 52 到第 95 字节。

![Figure 46-7: TCP stream categories and window after sending usable window bytes — This diagram shows the result of the device sending all the bytes that it is allowed to transmit in its usable window. It is the same as Figure 46-6, except that all the bytes in category 3 have moved to category 2. The usable window is now zero and will remain so until it receives an acknowledgment for bytes in category 2. / 图 46-7：发送可用窗口中的字节后的 TCP 流类别与窗口——此图展示了设备将其可用窗口中所有允许传输的字节全部发出后的结果。它与图 46-6 相同，只是类别 3 中的所有字节都已移入类别 2。此时可用窗口变为零，并且会一直保持为零，直到收到对类别 2 中字节的确认。](images/fig_46_7.png)

### Processing Acknowledgments and Sliding the Send Window / 处理确认与滑动发送窗口

Some time later, the destination device sends back a message to the sender and provides an acknowledgment. The destination device will not specifically list out the bytes that it has acknowledged, because as I said earlier, listing the bytes would be inefficient. Instead, the destination device will acknowledge a range of bytes that represents the longest contiguous sequence of bytes it has received since the ones it had previously acknowledged.

过了一段时间，目标设备向发送端发回一条报文并提供确认。目标设备不会逐一列出它所确认的字节，因为正如我前面提到的，那样做效率太低。相反，目标设备会确认一段字节范围，这段范围代表了自上次已确认字节以来它所收到的最长连续字节序列。

For example, let’s suppose that the bytes already sent but not yet acknowledged at the start of the example (bytes 32 to 45) were transmitted in four different segments. These segments carried bytes 32 to 34, 35 to 36, 37 to 41, and 42 to 45, respectively. The first, second, and fourth segments arrived, but the third did not. The receiver will send back an acknowledgment only for bytes 32 to 36 (32 to 34 and 35 to 36). The receiver will hold bytes 42 to 45 but won’t acknowledge them, because this would imply that the receiver has received bytes 37 to 41, which have not shown up yet. This is necessary because TCP is a cumulative acknowledgment system that can use only a single number to acknowledge data. That number is the number of the last contiguous byte in the stream that was successfully received. Let’s also say that the destination keeps the window size the same at 20 bytes.

例如，假设在本例一开始已发送但尚未确认的字节（第 32 到第 45 字节）是通过四个不同的报文段传输的，它们分别承载第 32–34、35–36、37–41 和 42–45 字节。第一、第二和第四个报文段成功到达，但第三个报文段丢失了。此时接收端只会发回对第 32 到第 36 字节（即 32–34 和 35–36）的确认。接收端会暂存第 42 到第 45 字节，但不会确认它们，因为确认它们就意味着接收端声称自己已经收到了尚未到达的第 37 到第 41 字节。这是必需的，因为 TCP 是一个**累计确认**（cumulative acknowledgment）系统，只能使用单个数字来确认数据——这个数字就是流中成功接收到的最后一个连续字节的编号。同时假设目标端将窗口大小保持在 20 字节不变。

> **NOTE** An optional feature called selective acknowledgments does allow noncontiguous blocks of data to be acknowledged. This is explained in Chapter 49’s section named “TCP Noncontiguous Acknowledgment Handling and Selective Acknowledgment (SACK)”; we’ll ignore this complication for now.
>
> **注意：** 一个名为“选择性确认”（selective acknowledgments，SACK）的可选特性确实允许对不连续的数据块进行确认。这将在第 49 章“TCP 非连续确认处理与选择性确认（SACK）”一节中介绍；这里我们先忽略这个复杂情况。

When the sending device receives this acknowledgment, it will be able to transfer some of the bytes from category 2 to category 1, because they have now been acknowledged. When it does so, something interesting will happen. Since 5 bytes have been acknowledged, and the window size didn’t change, the sender is allowed to send 5 more bytes. In effect, the window shifts or slides over to the right in the timeline. At the same time 5 bytes move from category 2 to category 1, 5 bytes move from category 4 to category 3, creating a new usable window for subsequent transmission. So, after the groups receive the acknowledgment, they will look like what you see in Figure 46-8. The byte ranges will be as follows:

当发送设备收到这个确认后，它就可以把一部分字节从类别 2 转移到类别 1，因为它们现已得到确认。这样做时会发生一件有趣的事：由于有 5 个字节获得了确认，且窗口大小没有变化，发送端便获准再发送 5 个字节。实际上，窗口在时间线上向右移动（滑动）了。在 5 个字节从类别 2 移入类别 1 的同时，也有 5 个字节从类别 4 移入类别 3，从而为后续传输腾出了新的可用窗口。因此，在收到确认后，各组字节的状态将如图 46-8 所示，其字节范围如下：

1. The bytes sent and acknowledged are bytes 1 to 36.

   已发送并已确认的字节是第 1 到第 36 字节。

2. The bytes sent but not yet acknowledged are bytes 37 to 51.

   已发送但尚未确认的字节是第 37 到第 51 字节。

3. The bytes not yet sent for which the recipient is ready are bytes 52 to 56.

   尚未发送但接收端已准备好接收的字节是第 52 到第 56 字节。

4. The bytes not yet sent for which the recipient is not ready are bytes 57 to 95.

   尚未发送且接收端尚未准备好接收的字节是第 57 到第 95 字节。

![Figure 46-8: Sliding the TCP send window — After receiving acknowledgment for bytes 32 to 36, the bytes move from category 2 to 1 (shown in dark shading). The send window shown in Figure 46-7 slides right by 5 bytes; shifting 5 bytes from category 4 to 3, and opening a new usable window. / 图 46-8：滑动 TCP 发送窗口——收到对第 32 至 36 字节的确认后，这些字节从类别 2 移入类别 1（图中以深色阴影表示）。图 46-7 中的发送窗口向右滑动 5 个字节，将 5 个字节从类别 4 移入类别 3，从而打开了一个新的可用窗口。](images/fig_46_8.png)

This process will occur each time an acknowledgment is received, thereby causing the window to slide across the entire stream in order to be transmitted. And thus, ladies and gentlemen, you have the TCP sliding window acknowledgment system!

每收到一次确认，上述过程就会发生一次，从而使窗口沿着整个待传输的字节流不断向右滑动。各位，这就是 TCP 滑动窗口确认系统！

It is a very powerful technique that allows TCP to easily acknowledge an arbitrary number of bytes using a single acknowledgment number. It provides reliability to the byte-oriented protocol without spending time on an excessive number of acknowledgments. For simplicity, the example I’ve used here leaves the window size constant, but in reality, it can be adjusted to allow a recipient to control the rate at which data is sent, thereby enabling flow control and congestion handling.

这是一项非常强大的技术，它使 TCP 能够仅凭单个确认号就轻松确认任意数量的字节。它为这个面向字节的协议提供了可靠性，同时又不会浪费时间发送过多的确认报文。为了简单起见，我在这里的示例中让窗口大小保持不变，但在实际情况中，窗口大小可以动态调整，以便接收端控制数据的发送速率，从而实现流量控制和拥塞处理。

> **KEY CONCEPT** When a device gets an acknowledgment for a range of bytes, it knows the destination has successfully received them. It moves them from the “sent but unacknowledged” to the “sent and acknowledged” category. This causes the send window to slide to the right, allowing the device to send more data.
>
> **核心概念：** 当设备收到某段字节范围的确认时，它就知道目标端已成功接收这些字节，于是将其从“已发送但尚未确认”类别移入“已发送并已确认”类别。这会使发送窗口向右滑动，从而允许设备发送更多数据。

### Dealing with Missing Acknowledgments / 处理缺失的确认

But what about bytes 42 through 45 in the example shown in Figure 46-8? Until segment 3 (containing bytes 37 to 41) shows up, the receiving device will not send an acknowledgment for those bytes, and it won’t send any others that show up after it. The sending device will be able to send the new bytes that were added to category 3, namely, bytes 52 to 56. The sending device will then stop, and the window will be stuck on bytes 37 to 41.

那么，图 46-8 示例中的第 42 到第 45 字节怎么办呢？在第 3 个报文段（包含第 37 到第 41 字节）到达之前，接收设备不会发送对这些字节的确认，也不会确认之后到达的任何其他字节。发送设备可以发出新加入类别 3 的字节（即第 52 到第 56 字节），但随后就会停下来，窗口将卡在第 37 到第 41 字节处。

> **KEY CONCEPT** TCP acknowledgments are cumulative and tell a transmitter that the receiving device successfully received all the bytes up to the sequence number indicated in the acknowledgment. Thus, if the receiving device receives bytes out of order, the device cannot acknowledge them until all the preceding bytes are received.
>
> **核心概念：** TCP 确认是累计式的，它告知发送端：接收设备已成功收到直到确认号所指序列号为止的全部字节。因此，如果接收设备乱序收到了某些字节，在前面所有缺失的字节都收到之前，它无法对这些后续字节进行确认。

Like the PAR system, TCP includes a system for timing transmissions and retransmitting. Eventually, the TCP device will resend the lost segment. Unfortunately, one drawback of TCP is that since it does not separately acknowledge segments, it may have to retransmit other segments that the recipient actually received (such as the segment with bytes 42 to 45). This starts to get very complex, as I discussed in the topic on TCP retransmissions in Chapter 49.

与 PAR 系统一样，TCP 也包含一套用于传输计时和重传的机制。最终，TCP 设备会重传丢失的报文段。遗憾的是，TCP 的一个缺点在于，由于它不对各个报文段分别进行确认，它可能不得不连带重传一些接收端实际上已经收到的其他报文段（例如包含第 42 到第 45 字节的报文段）。正如我在第 49 章关于 TCP 重传的主题中所讨论的，这会变得非常复杂。

### More Information on TCP Sliding Windows / 关于 TCP 滑动窗口的更多信息

Despite the length of this explanation, the preceding is just a summary description of the overall operation of sliding windows. This chapter does not include all of the modifications used in modern TCP! As you can see, the sliding window mechanism is at the heart of the operation of TCP as a whole. In the chapter that describes segments and discusses data transfer, you will see in more detail how TCP transmitters decide how and when to create segments for transmission. Chapter 49 provides much more information about how sliding windows enable a device to manage the flow of data to it on a TCP connection. It also discusses special problems that can arise if window size is not carefully managed and how you can avoid problems such as congestion in TCP implementations through key changes to the basic sliding window mechanism described in this section.

尽管这段解释已经很长了，但前面所述还只是滑动窗口整体运行方式的概要说明，本章并未涵盖现代 TCP 中使用的所有改进！正如你所看到的，滑动窗口机制是整个 TCP 运行的核心。在介绍报文段和讨论数据传输的章节中，你将更详细地了解 TCP 发送端如何以及何时决定创建报文段进行传输。第 49 章则提供了更多信息，说明滑动窗口如何使设备能够管理 TCP 连接上的入站数据流，同时还讨论了如果不仔细管理窗口大小可能会出现的特殊问题，以及如何通过对本节所述基本滑动窗口机制进行关键改进，来避免 TCP 实现中的拥塞等问题。

## TCP Ports, Connections, and Connection Identification / TCP 端口、连接与连接标识

The two TCP/IP transport layer protocols, TCP and UDP, play the same architectural role in the protocol suite, but do it in very different ways. In fact, one of the few functions that the two have in common is that they both provide a method of transport layer addressing and multiplexing. Through the use of ports, both protocols allow the data from many different application processes to be aggregated and sent through the IP layer, and then returned up the stack to the proper application process on the destination device. I explain TCP ports in detail in Chapter 43.

TCP/IP 协议族中的两个传输层协议——TCP 和 UDP——在协议体系结构中扮演着相同的角色，但实现方式却大不相同。事实上，二者为数不多的共同功能之一，就是都提供了传输层寻址和多路复用机制。通过使用端口，这两个协议都允许将来自多个不同应用进程的数据汇聚起来通过 IP 层发送，并在目标设备上沿协议栈向上交还给正确的应用进程。我在第 43 章中对 TCP 端口做了详细介绍。

Despite this commonality, TCP and UDP diverge somewhat even in how they deal with processes. UDP is a connectionless protocol, which means that devices do not set up a formal connection before sending data. UDP does not have to use sliding windows or keep track of how long it has been since UDP sent a transmission and so forth. When the UDP layer on a device receives data, it just sends it to the process that the destination port indicates, and that’s that. UDP can seamlessly handle any number of processes that are sending it messages because UDP handles them all identically.

尽管存在这一共同点，TCP 和 UDP 在处理进程的方式上也颇有分歧。UDP 是无连接协议，这意味着设备在发送数据前不会建立正式连接。UDP 无需使用滑动窗口，也无需跟踪距离上次发送已经过了多久等等。当设备上的 UDP 层收到数据时，它只是直接把数据交给目的端口所指示的进程，仅此而已。由于 UDP 对所有进程发来的报文都一视同仁，它可以毫不费力地处理任意数量的进程。

In contrast, since TCP is connection-oriented, it has many more responsibilities. Each TCP software layer needs to be able to support connections to several other TCPs simultaneously. The operation of each connection is separate from each other connection, and the TCP software must manage each operation independently. TCP must be sure that it not only routes data to the right process, but that it also manages transmitted data on each connection without any overlap or confusion.

相比之下，由于 TCP 是面向连接的，它肩负着多得多的职责。每个 TCP 软件层都需要能够同时支持与其他多个 TCP 实体的连接。每条连接的运行都与其他连接相互独立，TCP 软件必须分别对它们进行管理。TCP 不仅要确保将数据送达正确的进程，还要确保在每条连接上独立管理传输的数据，不会发生任何重叠或混淆。

The first consequence of this is that TCP must uniquely identify each connection. It does this by using the pair of socket identifiers that correspond to the two endpoints of the connection, where a socket is simply the combination of the IP address and the port number of each process. This means a socket pair contains four pieces of information: source address, source port, destination address, and destination port. Thus, TCP connections are sometimes said to be described by this addressing quadruple.

这样做的第一个后果是，TCP 必须能够唯一地标识每一条连接。它是通过使用对应于连接两个端点的一对**套接字（socket）标识符**来实现这一点的，其中“套接字”就是每个进程的 IP 地址和端口号的组合。这意味着一个套接字对（socket pair）包含四项信息：源地址、源端口、目的地址和目的端口。因此，有时也说 TCP 连接是由这一**寻址四元组**（addressing quadruple）来描述的。

I introduced this concept in Chapter 43, where I gave the example of a Hypertext Transfer Protocol (HTTP) request that a client sends at 177.41.72.6 to a website at 41.199.222.3. The server for that website will use well-known port number 80, so the server’s socket is 41.199.222.3:80. If the server assigns a client ephemeral port number 3022 for the web browser, the client socket is 177.41.72.6:3022. The overall connection between these devices can be described using this socket pair: (41.199.222.3:80, 177.41.72.6:3022).

我在第 43 章中引入过这个概念，当时举了这样一个例子：IP 为 177.41.72.6 的客户端向位于 41.199.222.3 的网站发送超文本传输协议（HTTP）请求。该网站的服务器使用熟知端口号 80，因此服务器的套接字是 41.199.222.3:80。如果为客户端的 Web 浏览器分配的临时端口号是 3022，那么客户端套接字就是 177.41.72.6:3022。这两台设备之间的整条连接就可以用这个套接字对来描述：(41.199.222.3:80, 177.41.72.6:3022)。

This identification of connections using both client and server sockets is what provides the flexibility in allowing multiple connections between devices that we probably take for granted on the Internet. For example, busy application server processes (such as web servers) must be able to handle connections from more than one client; otherwise, the Web would be pretty much unusable. Since the client and server’s socket identify the connection, this is no problem. At the same time that the web server maintains the connection, it can easily have another connection to say, port 2199 at IP address 219.31.0.44. The connection identifier that represents this is as follows: (41.199.222.3:80, 219.31.0.44:2199).

正是这种同时利用客户端和服务器套接字来标识连接的方式，带来了允许设备间建立多条连接的灵活性——在互联网上，我们大概早已把这一点视为理所当然了。例如，繁忙的应用服务器进程（如 Web 服务器）必须能够同时处理来自多个客户端的连接，否则万维网（Web）就几乎没法用了。由于连接是由客户端和服务器的套接字共同标识的，因此这完全没有问题。在 Web 服务器维持上述连接的同时，它还可以轻松地与 IP 地址 219.31.0.44 的端口 2199 建立另一条连接，代表该连接的标识符为：(41.199.222.3:80, 219.31.0.44:2199)。

In fact, you can have multiple connections from the same client to the same server. Each client process will be assigned a different ephemeral port number, so even if they all try to access the same server process (such as the web server process at 41.199.222.3:80), they will all have a different client socket and represent unique connections. This difference is what lets you make several simultaneous requests to the same website from your computer.

事实上，你甚至可以从同一台客户端向同一台服务器建立多条连接。每个客户端进程（或连接）都会被分配一个不同的临时端口号，因此即使它们都试图访问同一个服务器进程（例如 41.199.222.3:80 上的 Web 服务器进程），它们的客户端套接字也各不相同，从而代表彼此独立的唯一连接。正是这种差异，使你能够从自己的电脑上同时向同一个网站发起多个请求。

Again, TCP keeps track of each of these connections independently, so each connection is unaware of the others. TCP can handle hundreds or even thousands of simultaneous connections. The only limit is the capacity of the computer running TCP, and the bandwidth of the physical connections to it—the more connections running at once, the more each one has to share limited resources.

再次强调，TCP 会独立跟踪其中的每一条连接，每条连接彼此都毫不知情。TCP 可以同时处理数百甚至数千条连接。唯一的限制在于运行 TCP 的计算机本身的处理能力以及与之相连的物理链路带宽——同时运行的连接越多，每条连接就越需要与其余连接共享有限的资源。

> **KEY CONCEPT** Each device can handle simultaneous TCP connections to many different processes on one or more devices. The socket numbers of the devices in the connection, called the connection’s endpoints, identify each connection. Each endpoint consists of the device’s IP address and port number, so the four-way communication between client IP address and port number, and server IP address and port number identifies each connection.
>
> **核心概念：** 每台设备都可以同时维护与一台或多台设备上众多不同进程之间的 TCP 连接。每条连接由参与连接的设备的套接字号（称为连接的端点）来标识。每个端点由设备的 IP 地址和端口号组成，因此客户端 IP 地址与端口号、服务器 IP 地址与端口号这四项信息共同标识了每一条连接。

## TCP Common Applications and Server Port Assignments / TCP 常见应用与服务器端口分配

In the overview of TCP in Chapter 45, you saw that the protocol originally included the functions of both modern TCP and IP. TCP was split into TCP and IP in order to allow applications that didn’t need TCP’s complexity to bypass it, using the much simpler UDP as a transport layer protocol instead. This bypass was an important step in the development of the TCP/IP protocol suite, since there are several important protocols for which UDP is ideally suited, and even some for which TCP is more of a nuisance than a benefit.

在第 45 章对 TCP 的概述中，你了解到该协议最初同时包含了现代 TCP 和 IP 的功能。后来将 TCP 拆分为 TCP 和 IP，是为了让那些不需要 TCP 复杂性的应用程序能够绕过它，转而使用简单得多的 UDP 作为传输层协议。这一拆分是 TCP/IP 协议族发展过程中的重要一步，因为有若干重要协议非常适合使用 UDP，甚至对于某些协议来说，使用 TCP 反而弊大于利、纯属添乱。

Most commonly, however, UDP is used only in special cases. I describe the two types of applications that may be better suited to UDP than TCP in Chapter 44: applications where speed is more important than reliability, and applications that send only short messages infrequently. The majority of TCP/IP applications do not fall into these categories. Thus, even though the layering of TCP and IP means that most protocols aren’t required to use TCP, most of them do anyway. The majority of the protocols that use TCP employ all, or at least most, of the features that it provides. The establishment of a persistent connection is necessary for many interactive protocols, such as Telnet, as well as for ones that send commands and status replies, like HTTP. Reliability and flow control are essential for protocols like the File Transfer Protocol (FTP) or the email protocols, which send large files.

然而在大多数情况下，UDP 仅用于特殊场景。我在第 44 章中介绍了可能比 TCP 更适合 UDP 的两类应用：一类是速度比可靠性更重要的应用，另一类是只偶尔发送短报文的应用。绝大多数 TCP/IP 应用并不属于这两类。因此，尽管 TCP 和 IP 的分层意味着大多数协议并不强制要求使用 TCP，但它们实际上仍然都选择了 TCP。使用 TCP 的绝大多数协议都会利用它所提供的全部或至少大部分特性。对于许多交互式协议（如 Telnet）以及发送命令和状态回复的协议（如 HTTP）来说，建立持久连接是必需的；而对于文件传输协议（FTP）或电子邮件协议等需要传输大文件的协议来说，可靠性和流量控制则至关重要。

Table 46-1 shows some of the more significant application protocols that run on TCP. For each protocol, I have shown the well-known or registered port number that’s reserved for that protocol’s server process (clients use ephemeral ports, not the port numbers in the table). I have also shown the special keyword shortcut for each port assignment and provided brief comments on why the protocol is well matched to TCP.

表 46-1 列出了一些运行在 TCP 之上的较为重要的应用协议。对于每个协议，我都列出了为其服务器进程保留的熟知端口号或注册端口号（客户端使用的是临时端口，而非表中的端口号），同时还给出了每个端口分配对应的专用关键字简称，并简要说明了该协议为何适合使用 TCP。

![Table 46-1](images/table_46_1.png)

A couple of the protocols in Table 46-1 use both TCP and UDP in order to get the best of both worlds. UDP can send short, simple messages, while TCP moves larger files. Many of the protocols that use both TCP and UDP are actually utility/diagnostic protocols (such as Echo, Discard, and the Time Protocol). These are special cases, because their developers designed them to use both UDP and TCP specifically to allow their use for diagnostics on both protocols.

表 46-1 中有几个协议同时使用 TCP 和 UDP，以兼取两者之长：用 UDP 发送简短、简单的报文，用 TCP 传输较大的文件。许多同时使用 TCP 和 UDP 的协议实际上属于实用工具/诊断类协议（例如 Echo、Discard 和 Time Protocol）。这些属于特例，因为开发人员特意将它们设计为同时支持 UDP 和 TCP，以便在这两种协议上都能用于诊断测试。

I have not included an exhaustive list of TCP applications in Table 46-1. See Chapter 42 for common TCP/IP applications and port numbers, and also a reference to the full (massive) list of well-known and registered TCP server ports.

我并未在表 46-1 中穷尽所有 TCP 应用。有关常见的 TCP/IP 应用和端口号，以及完整的（极为庞大的）熟知和注册 TCP 服务器端口列表的参考信息，请参阅第 42 章。

# Chapter 47: TCP Basic Operation: Connection Establishment, Management, and Termination / 第 47 章：TCP 基本操作：连接建立、管理与终止

While I have described the Transmission Control Protocol (TCP) as connection-oriented, this term isn’t just any old characteristic of TCP. The overall operation of the entire protocol can be described in terms of how TCP software prepares, negotiates, establishes, manages, and terminates connections. TCP implementations certainly do more than handle connections, but the other major tasks they perform, such as data handling and providing reliability and flow control, can occur only over a stable connection. This stability makes connections the logical place to begin exploring the details of how TCP works.

尽管我一直将传输控制协议（TCP）描述为“面向连接”的协议，但这个词绝不仅仅是 TCP 的一个普通特征。整个协议的总体运作，都可以从 TCP 软件如何准备、协商、建立、管理和终止连接的角度来加以描述。TCP 实现所做的工作当然不止处理连接，但它执行的其他主要任务（例如数据处理、提供可靠性和流量控制等）都只能在稳定的连接之上进行。这种稳定性使“连接”成为我们开始深入探讨 TCP 工作细节的合乎逻辑的起点。

In this chapter, I describe TCP connections from start to finish. I begin with an overview of TCP’s operation by providing a summary of the finite state machine that formally defines the stages of a connection. State machines can be a bit mind-boggling when you read about them in standards, but a simplified, explained version provides an excellent high-level view of the life of a connection, so it is a good place to start.

在本章中，我将从头到尾介绍 TCP 连接。首先，我将通过概述正式定义连接各阶段的有限状态机，对 TCP 的运行机制进行总览。当你在标准文档中阅读状态机时，可能会觉得它有点令人头昏脑涨，但经过简化并加以解释的版本能够极佳地呈现一条连接的生命周期高层视图，因此非常适合作为切入点。

From there, I move on to provide details about TCP’s handling of connections. I describe how you prepare and set up connections and transmission control blocks (TCBs), and explain the difference between a passive and an active socket Open. I explain the three-way handshake that you can use to create a connection and the method by which parameters are exchanged and sequence numbers synchronized. I talk about how an established connection is managed, including the method by which TCP handles problem conditions and resets the connection when necessary. Finally, I describe how a connection can be terminated when it is no longer needed.

在此基础上，我将进一步详细介绍 TCP 对连接的处理方式：说明如何准备和建立连接以及传输控制块（TCB），解释被动套接字打开（passive Open）与主动套接字打开（active Open）之间的区别；阐述用于创建连接的三次握手，以及交换参数和同步序列号的方法；讨论如何管理已建立的连接，包括 TCP 处理异常情况以及在必要时重置连接的方法；最后，我将介绍在不再需要连接时如何将其终止。

> **BACKGROUND INFORMATION:** The following detailed sections assume that you’re familiar with the concepts in the previous chapter, especially the notion of sequence numbers.
>
> **背景知识：** 接下来的详细章节假设读者已熟悉上一章中的概念，尤其是序列号（sequence number）的概念。

## TCP Operational Overview and the TCP Finite State Machine (FSM) / TCP 运行概述与 TCP 有限状态机（FSM）

It is essential that all devices that implement a networking protocol do so in a consistent manner. Otherwise, one device might behave in a manner that the other would not expect. Naturally, this inconsistency is why there are standards that describe the operation of each protocol. The problem with a protocol like TCP is that it performs so many tasks that it is difficult to specify the exact operation of all aspects of the protocol succinctly.

所有实现某种网络协议的设备都必须以一致的方式来实现，这一点至关重要。否则，一台设备的行为可能会超出另一台设备的预期。自然，正是为了避免这种不一致，才需要制定描述每种协议运行方式的标准。然而，像 TCP 这样的协议存在一个问题：它执行的任务如此之多，以至于很难简洁地规定协议方方面面的确切操作。

One way that computer scientists describe how a complex protocol works is through a theoretical tool called a *finite state machine (FSM)*. An FSM attempts to describe a protocol or algorithm by considering it like a virtual machine that progresses through a series of stages of operation in response to various occurrences.

计算机科学家描述复杂协议工作原理的一种方法，是使用一种名为*有限状态机（finite state machine，简称 FSM）*的理论工具。FSM 试图将协议或算法视作一台虚拟机，它会针对各种发生的情况经历一系列运行阶段，从而对协议或算法进行刻画。

### Basic FSM Concepts / FSM 的基本概念

You need to understand the following four essential concepts to comprehend the workings of an FSM:

要理解 FSM 的工作原理，需要掌握以下四个核心概念：

- **State:** The particular circumstance or status that describes the protocol software on a machine at a given time.

  **状态（State）：** 描述某台机器上的协议软件在给定时刻所处特定情形或状况。

- **Transition:** The act of moving from one state to another.

  **转换（Transition）：** 从一个状态移动到另一个状态的动作。

- **Event:** Something that causes a transition to occur between states.

  **事件（Event）：** 导致状态之间发生转换的诱因。

- **Action:** Something a device does in response to an event before it transitions to another state.

  **动作（Action）：** 设备在转换到另一个状态之前，为响应某个事件而执行的操作。

An FSM describes the protocol by explaining all the different states the protocol can be in, the events that can occur in each state, what actions are taken in response to the events, and what transitions happen as a result. The protocol usually starts in a particular beginning state when it is first run. It then follows a sequence of steps that get it into a regular operating state, and moves to other states in response to particular types of input or other circumstances. The state machine is called *finite* because there are a limited number of states.

FSM 通过说明协议可能处于的所有不同状态、每个状态下可能发生的事件、响应事件时采取的动作以及由此产生的状态转换，来描述整个协议。协议在首次运行时通常从一个特定的初始状态开始，随后经过一系列步骤进入常规运行状态，并根据特定类型的输入或其他情况转换到其他状态。之所以称为*有限*状态机，是因为它的状态数量是有限的。

### The Simplified TCP FSM / 简化的 TCP 有限状态机

In the case of TCP, the FSM describes the life stages of a connection. Each connection between one TCP device and another begins in a null state where there is no connection and then proceeds through a series of states until a connection is established. The connection remains in that state until something occurs to cause the connection to be closed again, at which point it proceeds through another sequence of transitional states and returns to the closed state.

就 TCP 而言，FSM 描述了一条连接的各个生命阶段。两台 TCP 设备之间的每条连接都从尚无连接的空状态开始，然后经过一系列状态直至连接建立。连接会一直保持在已建立状态，直到发生某些事情促使其再次关闭；此时，它会经过另一系列过渡状态，最终回到关闭状态。

> **KEY CONCEPT:** Many computer scientists use the finite state machine (FSM) to describe the operation of a protocol or algorithm. The FSM describes the different actions that a piece of software takes over time by defining a finite number of operating states, events that can cause transitions between states, and actions taken in response to events.
>
> **核心概念：** 许多计算机科学家使用有限状态机（FSM）来描述协议或算法的运行过程。FSM 通过定义有限数量的运行状态、可能导致状态间转换的事件以及响应事件所采取的动作，来刻画软件随时间执行的不同操作。

The full description of the states, events, and transitions in a TCP connection is lengthy and complicated. This is not surprising, because those three elements would cover much of the entire TCP standard. That level of detail would be a good cure for insomnia, but not much else. However, a simplified look at the TCP FSM will help give you a nice overall feel for how TCP establishes connections and then functions when a connection has been created.

对 TCP 连接中所有状态、事件和转换的完整描述既冗长又复杂。这并不奇怪，因为这三个要素几乎涵盖了整个 TCP 标准的大部分内容。那样繁琐的细节除了用来治失眠之外，恐怕用处不大。不过，对 TCP FSM 进行简化梳理，能够让你很好地从整体上把握 TCP 如何建立连接，以及在连接创建后如何运作。

Table 47-1 briefly explains each of the TCP states in a TCP connection, the main events that occur in each state, and what actions and transitions occur as a result. For brevity, three abbreviations are used for the three types of messages that control transitions between states, which correspond to the TCP header flags that are set to indicate that a message is serving that function. These are as follows:

表 47-1 简要解释了 TCP 连接中的各个 TCP 状态、每个状态下发生的主要事件，以及由此引发的动作和转换。为简洁起见，下文使用三个缩写来表示控制状态转换的三种消息类型，它们对应于 TCP 首部中用来表明消息功能的标志位：

- **SYN:** A Synchronize message; initiates and establishes a connection. It is so named since one of its functions is to synchronize sequence numbers between devices.

  **SYN：** 同步消息（Synchronize），用于发起和建立连接。之所以如此命名，是因为其功能之一是在设备之间同步序列号。

- **FIN:** A Finish message, which is a TCP segment with the FIN bit set; it indicates that a device wants to terminate the connection.

  **FIN：** 结束消息（Finish），即置位了 FIN 比特的 TCP 报文段，表明设备希望终止连接。

- **ACK:** An Acknowledgment message; indicates receipt of a message such as a SYN or a FIN.

  **ACK：** 确认消息（Acknowledgment），表示已收到某条消息（例如 SYN 或 FIN）。

Again, I have not shown every possible transition, just the ones normally followed in the life of a connection. Error conditions also cause transitions, but including these would move us well beyond a simplified state machine. The FSM, including how state transitions occur, is illustrated in Figure 47-1.

再次说明，我并未列出所有可能的状态转换，而只展示了连接生命周期中通常遵循的那些转换。错误条件同样会导致状态转换，但将它们包含进来就会远远超出简化状态机的范畴。该 FSM 及其状态转换方式如图 47-1 所示。

It’s important to remember that this state machine is followed for *each* connection. This means that, at any given time, TCP may be in one state for one connection to socket X, and in another for its connection to socket Y. Also, the typical movement between states for the two processes in a particular connection is not symmetric, because the roles of the devices are not symmetric. For example, one device initiates a connection, and the other responds; one device starts termination, and the other replies. There is also an alternate path taken for connection establishment and termination if both devices initiate simultaneously (which is unusual, but can happen). This is shown by the shading in Figure 47-1.

需要牢记的是，*每一条*连接都会各自遵循这个状态机。这意味着在任意给定时刻，TCP 在与套接字 X 的连接上可能处于一种状态，而在与套接字 Y 的连接上可能处于另一种状态。此外，同一连接中两个进程在各状态之间的典型迁移并不是对称的，因为两台设备所扮演的角色并不对称。例如，一台设备发起连接，另一台设备响应；一台设备启动终止，另一台设备回复。如果两台设备同时发起连接建立或终止（这种情况很少见，但确实可能发生），则会走另一条替代路径。图 47-1 中通过阴影标出了这些情况。

![Table 47-1](images/table_47_1.png)

![Table 47-1 (continued)](images/table_47_1_cont.png)

Thus, for example, at the start of connection establishment, the two devices will take different routes to get to the ESTABLISHED state. One device (the server usually) will pass through the LISTEN state, while the other (the client) will go through SYN-SENT state. Similarly, one device will initiate connection termination and take the path through the FIN-WAIT-1 state in order to get back to the CLOSED state; the other will go through the CLOSE-WAIT and LAST-ACK states. However, if both try to open at once, they each proceed through SYN-SENT and SYN-RECEIVED states, and if both try to close at once, they go through FIN-WAIT-1, CLOSING, and TIME-WAIT states roughly simultaneously.

因此举例来说，在连接建立开始时，两台设备会走不同的路径进入 ESTABLISHED 状态：一台设备（通常是服务器）会经过 LISTEN 状态，而另一台设备（客户端）会经过 SYN-SENT 状态。类似地，一台设备发起连接终止时，会经过 FIN-WAIT-1 状态返回 CLOSED 状态；另一台设备则会经过 CLOSE-WAIT 和 LAST-ACK 状态。不过，如果双方同时尝试打开连接，它们会各自经过 SYN-SENT 和 SYN-RECEIVED 状态；如果双方同时尝试关闭连接，它们会大致同时经过 FIN-WAIT-1、CLOSING 和 TIME-WAIT 状态。

Although FSM may seem a bit intimidating at first, if you spend a few minutes with it, you can get a good handle on how TCP works. The FSM will be of great use in making sense of the connection establishment and termination processes discussed later in this chapter, and reading those sections will help you make sense of the FSM.

虽然 FSM 一开始可能显得有点吓人，但只要花上几分钟研究一下，你就能很好地掌握 TCP 的运作方式。在理解本章后面讨论的连接建立和终止过程时，FSM 会派上大用场；而阅读那些章节反过来也会帮助你更好地理解 FSM。

> **KEY CONCEPT:** The TCP finite state machine (FSM) describes the sequence of steps that both devices take in a TCP session as they establish, manage, and close the connection. Each device may take a different path through the states, because under normal circumstances, the operation of the protocol is not symmetric—one device initiates connection establishment or termination, and the other responds.
>
> **核心概念：** TCP 有限状态机（FSM）描述了 TCP 会话中的两台设备在建立、管理和关闭连接时所经历的一系列步骤。每台设备可能会沿着不同的状态路径前进，因为在正常情况下，协议的运行是不对称的——一台设备发起连接建立或终止，另一台设备进行响应。

![Figure 47-1: The TCP finite state machine (FSM) This diagram illustrates the simplified TCP FSM. The shadings are not an official part of the definition of the FSM; I have added them to show more clearly the sequences the two devices took to open and close a link. For establishment and termination, there is a regular sequence, in which the initiating and responding devices go through different states, and a simultaneous sequence, in which each uses the same sequence. / 图 47-1：TCP 有限状态机（FSM）。该图展示了简化的 TCP FSM。图中的阴影并非 FSM 正式定义的一部分，是我为了更清楚地显示两台设备在打开和关闭链路时所遵循的序列而添加的。对于连接的建立与终止，既有发起方与响应方经历不同状态的常规序列，也有双方使用相同序列的同时操作序列。](images/fig_47_1.png)

## TCP Connection Preparation / TCP 连接准备

In Chapter 43, I raised an important point about TCP operation, particularly that it must be capable of handling many connections simultaneously. For this reason, we must uniquely identify each connection using the quadruple of the socket identifiers (IP address and port number) for each of the two devices on the connection. The process of setting up, managing, and terminating a connection is performed independently for each connection.

在第 43 章中，我曾提出过关于 TCP 运行的一个重要观点，即它必须能够同时处理大量连接。为此，我们必须使用连接两端两台设备的套接字标识符（IP 地址和端口号）所组成的四元组来唯一标识每一条连接。建立、管理和终止连接的过程，都是针对每条连接独立执行的。

### Storing Connection Data: The Transmission Control Block (TCB) / 存储连接数据：传输控制块（TCB）

Since each connection is distinct, we must maintain data about each connection separately. TCP uses a special data structure for this purpose, called a *transmission control block (TCB)*. The TCB contains all the important information about the connection, such as the two socket numbers that identify it and pointers to buffers that hold incoming and outgoing data. The TCB also implements the sliding window mechanism. It holds variables that keep track of the number of bytes received and acknowledged, bytes received and not yet acknowledged, current window size, and so forth. Each device maintains its own TCB for the connection.

由于每条连接都是彼此独立的，我们必须分别为每条连接维护各自的数据。TCP 为此使用了一种专门的数据结构，称为*传输控制块（transmission control block，简称 TCB）*。TCB 包含有关该连接的所有重要信息，例如标识该连接的两个套接字编号，以及指向存放传入和传出数据的缓冲区的指针。TCB 还用于实现滑动窗口机制：它保存了若干变量，用于跟踪已接收并已确认的字节数、已接收但尚未确认的字节数、当前窗口大小等等。连接两端的每台设备都会为该连接维护各自的 TCB。

Before the process of setting up a TCP connection can begin, the devices on each end must perform some “prep work.” One of the tasks required in order to prepare for the connection is to set up the TCB that will be used to hold information about it. This is done right at the very start of the connection establishment process, when each device transitions out of the CLOSED state.

在开始建立 TCP 连接的过程之前，两端的设备都必须完成一些“准备工作”。准备连接所需的任务之一，就是建立用于存放连接信息的 TCB。这一步正是在连接建立过程的最开始、当每台设备从 CLOSED 状态向外转换时完成的。

### Active and Passive Opens / 主动打开与被动打开

TCP/IP is based on the client/server model of operation, and TCP connection setup is based on the existence of these roles as well. The client and server each prepare for the connection by performing an *Open* operation. However, there are two different kinds of Open operations:

TCP/IP 基于客户机/服务器（client/server）运行模式，TCP 连接的建立同样依赖于这两个角色的存在。客户机和服务器各自通过执行一次*打开（Open）*操作来为连接做准备。不过，Open 操作分为两种不同的类型：

- **Active Open:** A client process using TCP takes the active role and initiates the connection by sending a TCP message to start the connection (a SYN message).

  **主动打开（Active Open）：** 使用 TCP 的客户机进程扮演主动角色，通过发送一条启动连接的 TCP 消息（即 SYN 消息）来发起连接。

- **Passive Open:** A server process designed to use TCP takes a more “laid-back” approach. It performs a passive Open by contacting TCP and saying, “I’m here, and I’m waiting for clients that may wish to talk to me to send me a message on the following port number.” The Open is called passive because, aside from indicating that the process is listening, the server process does nothing. A passive Open can specify that the server is waiting for an active Open from a specific client, though not all TCP/IP APIs support this capability. More commonly, a server process is willing to accept connections from all comers. Such a passive Open is said to be *unspecified*.

  **被动打开（Passive Open）：** 设计为使用 TCP 的服务器进程采取了一种更为“佛系”的做法。它通过联系 TCP 并宣告“我在这里，正在等待可能想与我通信的客户机在以下端口号上给我发消息”，从而执行被动打开。之所以称其为被动，是因为除了表明该进程正在监听之外，服务器进程什么也不做。被动打开可以指定服务器正在等待来自某个特定客户机的主动打开，尽管并非所有 TCP/IP API 都支持这一能力。更常见的情况是，服务器进程愿意接受所有来访客户机的连接，这种被动打开被称为*未指定（unspecified）*的被动打开。

> **KEY CONCEPT:** A client process initiates a TCP connection by performing an active Open, sending a SYN message to a server. A server process using TCP prepares for an incoming connection request by performing a passive Open. For each TCP session, both devices create a data structure, called a transmission control block (TCB), that is used to hold important data related to the connection.
>
> **核心概念：** 客户机进程通过执行主动打开、向服务器发送 SYN 消息来发起 TCP 连接。使用 TCP 的服务器进程则通过执行被动打开来为传入的连接请求做准备。对于每个 TCP 会话，两台设备都会创建一个称为传输控制块（TCB）的数据结构，用于保存与该连接相关的重要数据。

### Preparation for Connection / 连接准备

Both the client and the server create the TCB for the connection at the time that they perform the Open. The client already knows the IP addresses and port numbers for both the client process and the server process it is trying to reach, so it can use these to uniquely identify the connection and the TCB that goes with it.

客户机和服务器都会在执行 Open 操作的同时为该连接创建 TCB。客户机已经知道自己进程以及所要联系的服务器进程的 IP 地址和端口号，因此它可以直接用这些信息来唯一标识该连接及其对应的 TCB。

For the server, the concept of a TCB at this stage of the game is a bit more complex. If the server is waiting for a particular client, it can identify the connection using its own socket and the socket of the client for which it is waiting. Normally, however, the server doesn’t know which client is trying to reach it. In fact, more than one client could contact it at nearly the same time.

对于服务器而言，在这一阶段，TCB 的概念要稍微复杂一些。如果服务器正在等待某个特定客户机，它可以用自己的套接字和它所等待的客户机的套接字来标识连接。然而通常情况下，服务器并不知道哪个客户机会试图联系它；事实上，可能会有多台客户机几乎同时联系它。

In this case, the server creates a TCB with an unspecified (zero) client socket number and waits to receive an active Open. It then binds the socket number of the client to the TCB for the passive Open as part of the connection process. To allow the server to handle multiple incoming connections, the server process may perform several unspecified passive Opens simultaneously.

在这种情况下，服务器会创建一个客户机套接字编号未指定（为零）的 TCB，并等待接收主动打开请求。然后，在连接建立过程中，它会将该客户机的套接字编号绑定到该被动打开所对应的 TCB 上。为了使服务器能够处理多个传入连接，服务器进程可以同时执行多次未指定的被动打开。

The TCB for a connection is maintained throughout the connection and destroyed when the connection is completely terminated, and the device returns to the CLOSED state. TCP does include a procedure that handles the situation in which both devices perform an active Open simultaneously, as I discuss the next section.

一条连接的 TCB 会在整个连接期间持续保留，直到连接完全终止、设备返回 CLOSED 状态时才被销毁。TCP 确实包含一个用于处理两台设备同时执行主动打开情况的流程，我将在下一节中加以讨论。

## TCP Connection Establishment Process: The Three-Way Handshake / TCP 连接建立过程：三次握手

Before TCP can be employed for any actually useful purpose—that is, sending data—a connection must be set up between the two devices that wish to communicate. This process, usually called *connection establishment*, involves an exchange of messages that transitions both devices from their initial connection state (CLOSED) to the normal operating state (ESTABLISHED).

在将 TCP 用于任何真正有用的目的（即发送数据）之前，必须在希望通信的两台设备之间建立一条连接。这一过程通常称为*连接建立（connection establishment）*，它涉及一系列消息交换，使两台设备都从其初始连接状态（CLOSED）转换到常规运行状态（ESTABLISHED）。

### Connection Establishment Functions / 连接建立的功能

The connection establishment process actually accomplishes the following tasks as it creates a connection suitable for data exchange:

在创建适合数据交换的连接时，连接建立过程实际上完成了以下三项任务：

- **Contact and Communication:** The client and server make contact with each other and establish communication by sending each other messages. The server usually doesn’t even know which client it will be talking to before this point, so it discovers this during connection establishment.

  **建立联系与通信（Contact and Communication）：** 客户机与服务器通过互相发送消息来取得联系并建立通信。在此之前，服务器通常甚至不知道自己将与哪台客户机对话，因此它是在连接建立过程中才得知对方身份的。

- **Sequence Number Synchronization:** Each device lets the other know what initial sequence number it wants to use for its first transmission.

  **序列号同步（Sequence Number Synchronization）：** 每台设备都告知对方自己在第一次传输时希望使用的初始序列号。

- **Parameter Exchange:** The two devices exchange certain parameters that control the operation of the TCP connection.

  **参数交换（Parameter Exchange）：** 两台设备交换用于控制 TCP 连接运行的若干参数。

I’ll discuss the sequence number synchronization and parameter exchange tasks in the “TCP Connection Establishment Sequence Number Synchronization and Parameter Exchange” section later in this chapter.

我将在本章后面的“TCP 连接建立中的序列号同步与参数交换”一节中讨论序列号同步和参数交换这两项任务。

### Control Messages Used for Connection Establishment: SYN and ACK / 用于连接建立的控制消息：SYN 与 ACK

TCP uses control messages to manage the process of contact and communication. There aren’t, however, any special TCP control message types; all TCP messages use the same segment format. A set of control flags in the TCP header indicates whether a segment is being used for control purposes or just to carry data. As I introduced in the discussion of the TCP FSM earlier in the chapter, two control message types are used in connection setup, which are specified by setting the following two flags:

TCP 使用控制消息来管理建立联系与通信的过程。不过，并不存在什么特殊的 TCP 控制消息类型；所有 TCP 消息都使用相同的报文段格式。TCP 首部中的一组控制标志位指示某个报文段是用于控制目的还是仅用于承载数据。正如我在本章前面讨论 TCP FSM 时介绍的，连接建立过程中使用两种控制消息类型，它们通过置位以下两个标志来指定：

- **SYN:** Indicates that the segment is being used to initialize a connection. SYN stands for *synchronize*, in reference to the sequence number synchronization task in the connection establishment process.

  **SYN：** 表明该报文段正用于初始化一条连接。SYN 代表 *synchronize*（同步），指的是连接建立过程中的序列号同步任务。

- **ACK:** Indicates that the device sending the segment is conveying an acknowledgment for a message it has received (such as a SYN).

  **ACK：** 表明发送该报文段的设备正在对它收到的某条消息（例如 SYN）传达确认。

There are also other control bits (FIN, RST, PSH, and URG) that aren’t important to connection establishment, so I will discuss them in other topics. In common TCP parlance, a message with a control bit set is often named for that bit. For example, if the SYN control bit is set, the segment is often called a *SYN message*. Similarly, a segment with the ACK bit set is an *ACK message*, or even just an *ACK*.

还有其他一些控制比特（FIN、RST、PSH 和 URG），它们对连接建立并不重要，因此我将在其他主题中讨论。在常见的 TCP 术语习惯中，置位了某个控制比特的消息往往直接以该比特命名。例如，如果置位了 SYN 控制比特，该报文段通常就称为 *SYN 消息*。同理，置位了 ACK 比特的报文段就是 *ACK 消息*，甚至直接简称为 *ACK*。

### Normal Connection Establishment: The Three-Way Handshake / 常规连接建立：三次握手

To establish a connection, each device must send a SYN message and receive an ACK message for it from the other device. Thus, conceptually, we need to have four control messages pass between the devices. However, it’s inefficient to send a SYN and an ACK in separate messages when one could communicate both simultaneously. Thus, in the normal sequence of events in connection establishment, one of the SYNs and one of the ACKs are sent together by setting both of the relevant bits (a message sometimes called a *SYN+ACK*). This makes a total of three messages, and for this reason the connection procedure is called a *three-way handshake*.

要建立一条连接，每台设备都必须发送一条 SYN 消息，并收到对方针对该 SYN 消息回复的 ACK 消息。因此从概念上讲，需要在两台设备之间传递四条控制消息。然而，明明可以由一条消息同时传达 SYN 和 ACK，却把它们分成两条消息来发，显然效率不高。所以，在常规的连接建立流程中，其中一个 SYN 和其中一个 ACK 会通过同时置位两个相关比特而合并发送（这种消息有时称为 *SYN+ACK*）。这样总共只需要三条消息，正因如此，这一连接过程被称为*三次握手（three-way handshake）*。

> **KEY CONCEPT:** The normal process of establishing a connection between a TCP client and server involves the following three steps: The client sends a SYN message. The server sends a message that combines an ACK for the client’s SYN and contains the server’s SYN. And the client sends an ACK for the server’s SYN. This is called the TCP three-way handshake.
>
> **核心概念：** TCP 客户机与服务器之间建立连接的常规过程包含以下三个步骤：客户机发送一条 SYN 消息；服务器发送一条将对客户机 SYN 的 ACK 与服务器自身的 SYN 合并在一起的消息；客户机发送一条针对服务器 SYN 的 ACK。这就是 TCP 三次握手。

Table 47-2 describes in detail how the three-way handshake works (including a summary of the preparation discussed in the previous section). It is adapted from the table describing the TCP FSM (Table 47-1), but shows what happens for both the server and the client over time. Each row shows the state the device begins in, what action it takes in that state, and the state to which it transitions. The transmit and receive parts of each of the three steps of the handshake process are shown as well. The same process is also illustrated in Figure 47-2.

表 47-2 详细描述了三次握手的工作过程（其中包括上一节讨论的准备工作的摘要）。它由描述 TCP FSM 的表（表 47-1）改编而来，但按时间顺序同时展示了服务器和客户机两端发生的情况。每一行都列出了设备的起始状态、在该状态下采取的动作以及转换到的目标状态，并标注了握手过程三个步骤各自的发送和接收部分。同一过程也在图 47-2 中加以了说明。

![Table 47-2](images/table_47_2.png)

![Figure 47-2: TCP three-way handshake connection establishment procedure This diagram illustrates how a client and server establish a conventional connection. It shows how the three messages sent during the process and how each device transitions from the CLOSED state through intermediate states until the session is in the ESTABLISHED state. / 图 47-2：TCP 三次握手连接建立过程。该图展示了客户机与服务器如何建立常规连接，显示了该过程中发送的三条消息，以及每台设备如何从 CLOSED 状态经由中间状态转换到 ESTABLISHED 状态。](images/fig_47_2.png)

### Simultaneous Open Connection Establishment / 同时打开连接建立

TCP is also set up to handle the situation in which both devices perform an active Open instead of one doing a passive Open. This may occur if two clients are trying to reach each other instead of a client and a server. It is uncommon, however, and only happens under certain circumstances. Simultaneous connection establishment can also happen only if one of the devices uses a well-known port as its source port.

TCP 同样设计了处理两台设备都执行主动打开（而不是一方执行被动打开）这一情况的机制。如果两台客户机彼此试图联系对方，而非客户机联系服务器，就可能出现这种情况。不过，这种情况并不常见，仅在特定条件下才会发生。而且，同时连接建立也只有在其中一台设备使用熟知端口（well-known port）作为其源端口时才可能发生。

In the case of simultaneous open connection establishment, the steps are different for both devices. Each client will perform an active Open and will then proceed through both the SYN-SENT and SYN-RECEIVED states until the clients acknowledge each other’s SYNs. This means that there is no three-way handshake; instead, there is something like two simultaneous two-way handshakes. Each client sends a SYN, receives the other’s SYN, acknowledges the SYN with an ACK, and then waits for its own ACK.

在同时打开（simultaneous open）连接建立的情况下，两台设备所经历的步骤与常规方式不同。每台客户机都会执行主动打开，然后依次经过 SYN-SENT 和 SYN-RECEIVED 两个状态，直到双方都确认了对方的 SYN。这意味着这里不存在三次握手，取而代之的有点像是两次同时进行的两次握手：每台客户机发送一个 SYN，收到对方的 SYN，用 ACK 加以确认，然后等待对方确认自己的 SYN。

I have described the transaction for establishing open connections simultaneously, in a simplified way, in Table 47-3 and illustrated it in Figure 47-3. To limit the table size, I have shown the activities performed by the two devices occurring simultaneously (in the same row). In reality, the actions don’t need to occur at exactly the same time and probably won’t. All that must happen for the simultaneous procedure to be followed is that each device receives a SYN before getting an ACK for its own SYN, as Figure 47-3 shows.

我在表 47-3 中以简化的方式描述了同时建立连接的交互过程，并在图 47-3 中进行了图示。为了控制表格大小，我将两台设备执行的活动放在同一行中，显得好像完全同时发生一样。实际上，这些动作并不需要（而且很可能也不会）在完全相同的时刻发生。要触发这一同时打开流程，唯一需要满足的条件是：每台设备都在收到自己 SYN 的 ACK 之前收到了对方的 SYN，如图 47-3 所示。

![Table 47-3](images/table_47_3.png)

![Figure 47-3: TCP simultaneous open connection establishment procedure This diagram shows what happens when two devices try to open a connection to each other at the same time. In this case, instead of a three-way handshake, each sends a SYN and receives an ACK. They each follow the same sequence of states, which differs from both sequences in the normal three-way handshake. / 图 47-3：TCP 同时打开连接建立过程。该图展示了当两台设备同时尝试向对方打开连接时会发生什么情况。在这种情况下，不存在三次握手，而是双方各自发送一个 SYN 并接收一个 ACK。它们遵循完全相同的状态序列，这一序列与常规三次握手中的任意一方序列都不同。](images/fig_47_3.png)

> **KEY CONCEPT:** If one device setting up a TCP connection sends a SYN and then receives a SYN from the other device before it acknowledges its SYN, the two devices perform a simultaneous OPEN, which consists of the exchange of two independent SYN and ACK message sets. The end result is the same as the conventional three-way handshake, but the process of getting to the ESTABLISHED state is different.
>
> **核心概念：** 如果正在建立 TCP 连接的一台设备发送了 SYN，并在自己的 SYN 得到确认之前收到了对方的 SYN，那么这两台设备就会执行同时打开（simultaneous OPEN），即交换两组相互独立的 SYN 和 ACK 消息。其最终结果与常规三次握手相同，但到达 ESTABLISHED 状态的过程有所不同。

## TCP Connection Establishment Sequence Number Synchronization and Parameter Exchange / TCP 连接建立时的序列号同步与参数交换

The TCP three-way handshake describes the mechanism of message exchange that allows a pair of TCP devices to move from a closed state to one that is a ready-to-use, established connection. Connection establishment is about more than just passing messages between devices in order to establish communication. The TCP layers on the devices must also exchange information about the sequence numbers each device wants to use for its first data transmission. The layers must also exchange information about the parameters that will control how the connection operates. The sequence numbers exchange is usually called sequence number synchronization, and it is such an important part of connection establishment that the messages that each device sends to start the connection are called SYN (synchronization) messages.

TCP 三次握手描述了这样一种报文交换机制：它使一对 TCP 设备能够从关闭状态过渡到可供使用的已建立连接状态。连接建立并不仅仅是为了建立通信而在设备之间传递报文。双方设备上的 TCP 层还必须交换各自在第一次数据传输时打算使用的序列号信息，同时还必须交换用于控制连接如何运行的参数信息。序列号的交换通常称为序列号同步（sequence number synchronization），它是连接建立过程中如此重要的一部分，以至于每台设备为启动连接而发送的报文被称为 SYN（同步）报文。

You may recall from the TCP fundamentals discussion in Chapter 46 that TCP refers to each byte of data individually and uses sequence numbers to keep track of which bytes have been sent and received. Since each byte has a sequence number, we can acknowledge each byte, or more efficiently, use a single number to acknowledge a range of bytes received.

你可能还记得第 46 章中关于 TCP 基础知识的讨论：TCP 会单独标识每个数据字节，并使用序列号来跟踪哪些字节已发送、哪些字节已接收。由于每个字节都有序列号，我们既可以逐字节确认，也可以更高效地使用单个数字来确认收到的一整段字节。

In the example I gave in Chapter 46, I assumed that each device would start a connection by giving the first byte of data sent between them sequence number 1. A valid question is why wouldn’t we always just start off each TCP connection by sending the first byte of data with a sequence number of 1? The sequence numbers are arbitrary, after all, and this is the simplest method. In an ideal world, this would probably work, but we don’t live in an ideal world.

在第 46 章给出的示例中，我假设每台设备在建立连接时，都会给它们之间发送的第一个数据字节分配序列号 1。一个很合理的问题是：为什么我们不干脆在每次建立 TCP 连接时，都从序列号 1 开始发送第一个数据字节呢？毕竟序列号是任意的，而且这是最简单的方法。在理想世界中，这样做或许行得通，但我们并不生活在理想世界中。

The problem with starting off each connection with a sequence number of 1 is that it introduces the possibility of segments from different connections getting mixed up. Suppose we established a TCP connection and sent a segment containing bytes 1 through 30. However, a problem with the internetwork caused a delay with this segment, and eventually, the TCP connection itself was terminated. We then started up a new connection and again used a starting sequence number of 1. As soon as this new connection was started, however, the old segment with bytes labeled 1 to 30 showed up. The other device would erroneously think those bytes were part of the new connection.

每次连接都从序列号 1 开始的问题在于，它可能导致来自不同连接的报文段相互混淆。假设我们建立了一个 TCP 连接，并发送了一个包含字节 1 到字节 30 的报文段。然而，互联网络中的某个问题导致该报文段延迟，最终该 TCP 连接本身被终止。随后我们又启动了一个新连接，并再次使用 1 作为起始序列号。可是，新连接刚刚启动，那个标有字节 1 到 30 的旧报文段就突然出现了。对端设备就会错误地认为这些字节属于新连接。

This is but one of several similar problems that could occur. To avoid them, each TCP device, at the time a connection is initiated, chooses a 32-bit initial sequence number (ISN) for the connection. Each device has its own ISN, and those ISNs normally won’t be the same.

这只是可能发生的几种类似问题之一。为了避免这些问题，每台 TCP 设备在发起连接时，都会为该连接选择一个 32 位的初始序列号（ISN）。每台设备都有自己的 ISN，而且双方的 ISN 通常并不相同。

### Initial Sequence Number Selection / 初始序列号选择

Traditionally, each device chose the ISN by making use of a timed counter, like a clock of sorts, that was incremented every 4 microseconds. TCP initialized the counter when it started up, and then the counter’s value increased by one every 4 microseconds until it reached the largest 32-bit value possible (4,294,967,295), at which point it wrapped around to 0 and resumed incrementing. Any time a new connection was set up, the ISN was taken from the current value of this timer. Since it takes over 4 hours to count from 0 to 4,294,967,295 at 4 microseconds per increment, this virtually ensured that each connection would not conflict with any previous ones.

传统上，每台设备通过一个类似时钟的定时计数器来选择 ISN，该计数器每 4 微秒递增一次。TCP 在启动时初始化该计数器，随后计数器值每 4 微秒加 1，直到达到 32 位所能表示的最大值（4,294,967,295），此时它会回绕至 0 并继续递增。每当建立新连接时，ISN 就取自该定时器的当前值。由于每 4 微秒递增一次，从 0 计数到 4,294,967,295 需要超过 4 小时，这实际上确保了每个新连接都不会与之前的任何连接发生冲突。

One issue with this method is that it made ISNs predictable. A malicious person could write code to analyze ISNs and then predict the ISN of a subsequent TCP connection based on the ISNs used in earlier ones. Malicious hackers have exploited this security risk in the past (such as in the case of the famous Mitnick attack). To defeat the malicious hackers, implementations now use a random number in their ISN selection process.

这种方法的一个问题是它使 ISN 变得可以预测。恶意攻击者可以编写代码来分析 ISN，然后根据早期连接所使用的 ISN 来预测后续 TCP 连接的 ISN。过去曾有恶意黑客利用这一安全风险（例如著名的米特尼克攻击）。为了挫败恶意黑客，如今的 TCP 实现在 ISN 选择过程中会引入随机数。

### TCP Sequence Number Synchronization / TCP 序列号同步

Once each device chooses its ISN, it sends the ISN value to the other device in the Sequence Number field in the device’s initial SYN message. The device receiving the SYN responds with an ACK message that acknowledges the SYN (which may also contain its own SYN, as in step 2 of the three-way handshake). In the ACK message, the Acknowledgment Number field is set to the value of the ISN that is received from the other device plus one. This represents the next sequence number the device expects to receive from its peer; the ISN actually represents the sequence number of the last byte received (fictitious in this case, since the connection is new and nothing yet has been received).

一旦每台设备选定了自己的 ISN，它就会在初始 SYN 报文的“序列号”（Sequence Number）字段中将该 ISN 值发送给对方。收到 SYN 的设备会用一个确认该 SYN 的 ACK 报文进行响应（就像三次握手的第 2 步那样，该报文也可能同时包含它自己的 SYN）。在 ACK 报文中，“确认号”（Acknowledgment Number）字段被设置为从对端收到的 ISN 值加 1。这代表该设备期望从对端接收的下一个序列号；而 ISN 本身实际上代表最后接收到的字节的序列号（在此情况下是虚构的，因为连接是新建的，尚未收到任何数据）。

> **KEY CONCEPT:** As part of the process of connection establishment, each of the two devices in a TCP connection informs the other of the sequence number it plans to use for its first data transmission. Each device informs the other by putting the preceding sequence number in the Sequence Number field of its SYN message. The other device confirms this by incrementing that value and putting it into the Acknowledgment Number field of its ACK message, telling the other device that it is the sequence number it is expecting for the first data transmission. This process is called sequence number synchronization.
>
> **核心概念：** 作为连接建立过程的一部分，TCP 连接中的两台设备各自会通知对方自己计划在首次数据传输中使用的序列号。每台设备通过在 SYN 报文的“序列号”字段中填入该序列号的前一个数值来告知对方。另一台设备则将该数值加 1 并填入其 ACK 报文的“确认号”字段中以进行确认，从而告诉对方这就是它期望用于首次数据传输的序列号。这一过程称为序列号同步。

Here’s a simplified example of the three-way handshake steps (see Figure 47-4). I chose small ISNs for readability, but remember that ISNs can be any 32-bit number.

以下是三次握手步骤的简化示例（见图 47-4）。为了便于阅读，我选择了较小的 ISN，但请记住 ISN 可以是任意 32 位数字。

1. **Connection Request by Client** The client chooses an ISN for its transmissions of 4,567. It sends a SYN with the Sequence Number field set to 4,567.
   **客户端发起连接请求：** 客户端为其传输选择的 ISN 为 4,567。它发送一个“序列号”字段设为 4,567 的 SYN 报文。

2. **Acknowledgment and Connection Request by Server** The server chooses an ISN for its transmissions of 12,998. It receives the client’s SYN. It sends a SYN+ACK with an Acknowledgment Number field value of 4,568 (one more than the client’s ISN). This message has a Sequence Number field value of 12,998.
   **服务器确认并发起连接请求：** 服务器为其传输选择的 ISN 为 12,998。它收到客户端的 SYN 后，发送一个 SYN+ACK 报文，其中“确认号”字段值为 4,568（比客户端的 ISN 大 1），“序列号”字段值为 12,998。

3. **Acknowledgment by Client** The client sends an ACK with the Acknowledgment Number field set to 12,999.
   **客户端确认：** 客户端发送一个 ACK 报文，其“确认号”字段设为 12,999。

With the connection now established, the client will send data whose first byte will be given sequence number 4,568. The server’s first byte of data will be numbered 12,999.

随着连接现已建立，客户端发送的第一个数据字节将被赋予序列号 4,568，而服务器的第一个数据字节将被编号为 12,999。

![Figure 47-4: TCP sequence number synchronization — This diagram illustrates the same three-way handshake connection establishment procedure that I introduced in Figure 47-2, except this time I have shown the Sequence Number and Acknowledgment Number fields in each message, so that you can see how each of the two devices use them to establish initial sequence numbers for data exchange. / 图 47-4：TCP 序列号同步——该图展示了与图 47-2 中相同的三次握手连接建立过程，不同之处在于图中标出了每个报文中的“序列号”和“确认号”字段，以便你了解两台设备如何使用它们为数据交换确立初始序列号。](images/fig_47_4.png)

### TCP Parameter Exchange / TCP 参数交换

In addition to the initial sequence numbers, SYN messages also are designed to convey important parameters about how the connection should operate. TCP includes a flexible scheme for carrying these parameters, in the form of a variable-length Options field in the TCP segment format, which can be expanded to carry multiple parameters. In RFC 793, only a single parameter is defined to be exchanged during connection setup: maximum segment size (MSS). I explain the significance of this parameter in the TCP data transfer discussion in Chapter 48.

除了初始序列号之外，SYN 报文还被设计用来传递有关连接应如何运行的重要参数。TCP 提供了一种灵活的机制来携带这些参数，即 TCP 报文段格式中的可变长度“选项”（Options）字段，该字段可以扩展以携带多个参数。在 RFC 793 中，仅定义了在连接建立期间交换一个参数：最大报文段长度（MSS）。我将在第 48 章讨论 TCP 数据传输时解释该参数的重要性。

Each device sends the other the MSS that it wants to use for the connection; that is, if the device wishes to use a nondefault value. When receiving the SYN, the server records the MSS value that the client sent, and it will never send a segment larger than that value to the client. The client does the same for the server. The client and server MSS values are independent, so they can establish a connection where the client can receive larger segments than the server or vice versa.

如果某台设备希望使用非默认值，它会向对方发送自己希望在该连接中使用的 MSS。服务器在收到 SYN 时，会记录客户端发送的 MSS 值，且绝不会向客户端发送大于该值的报文段。客户端对服务器也是如此。客户端和服务器的 MSS 值彼此独立，因此它们可以建立这样一种连接：客户端能够接收比服务器更大的报文段，或者反之。

Later RFCs have defined additional parameters that may be exchanged during connection setup. Some of these include the following:

后来的 RFC 定义了更多可在连接建立期间交换的参数，其中包括以下几种：

- **Window Scale Factor** Allows a pair of devices to specify larger window sizes than would normally be possible given the 16-bit size of the TCP Window field.
  **窗口扩大因子（Window Scale Factor）：** 允许一对设备指定大于 TCP 16 位窗口字段通常所能表示的窗口大小。

- **Selective Acknowledgment Permitted** Allows a pair of devices to use the optional selective acknowledgment feature to allow only certain lost segments to be retransmitted.
  **允许选择性确认（Selective Acknowledgment Permitted）：** 允许一对设备使用可选的选择性确认功能，从而仅重传某些丢失的报文段。

- **Alternate Checksum Method** Lets devices specify an alternative method of performing checksums than the standard TCP checksum mechanism.
  **替代校验和方法（Alternate Checksum Method）：** 允许设备指定不同于标准 TCP 校验和机制的替代校验和计算方法。

## TCP Connection Management and Problem Handling / TCP 连接管理与问题处理

Once both of the devices in a TCP connection have completed connection setup and have entered the ESTABLISHED state, the TCP software is in its normal operating mode. The TCP software will package bytes of data into segments for transmission using the mechanisms described in Chapter 48. TCP will use the sliding windows scheme to control segment size and to provide flow control, congestion handling, and retransmissions as needed.

一旦 TCP 连接中的两台设备都完成了连接建立并进入 ESTABLISHED（已建立）状态，TCP 软件便处于正常运行模式。TCP 软件将使用第 48 章所述的机制把数据字节封装成报文段进行传输，并利用滑动窗口机制来控制报文段大小，以及按需提供流量控制、拥塞处理和重传功能。

Once in the sliding windows mode, both devices can remain there indefinitely. Some TCP connections can be very long-lived—in fact, some users maintain certain connections like Telnet sessions for hours or even days at a time. The following two circumstances can cause a connection to move out of the ESTABLISHED state:

一旦进入滑动窗口模式，两台设备就可以无限期地保持在该状态。某些 TCP 连接的生存期可能非常长——事实上，一些用户会连续数小时甚至数天保持诸如 Telnet 会话之类的连接。以下两种情况会导致连接脱离 ESTABLISHED 状态：

- **Connection Termination** Either of the devices decides to terminate the connection. This involves a specific procedure that I cover in the “TCP Connection Termination” section later in this chapter.
  **连接终止（Connection Termination）：** 任意一方设备决定终止连接。这涉及一个特定过程，我将在本章后面的“TCP 连接终止”一节中介绍。

- **Connection Disruption** A problem of some sort occurs and interrupts the connection.
  **连接中断（Connection Disruption）：** 发生了某种问题并打断了连接。

### The TCP Reset Function / TCP 复位功能

In order for it to live up to its job of being a reliable and robust protocol, TCP includes intelligence that allows it to detect and respond to various problems that can occur during an established connection. One of the most common is the half-open connection. This situation occurs when, due to some sort of problem, one device closes or aborts the connection without the other one knowing about it. This means one device is in the ESTABLISHED state, while the other may be in the CLOSED state (no connection) or some other transient state. This could happen if, for example, one device had a software crash and someone restarted it in the middle of a connection, or if some sort of glitch caused the states of the two devices to become unsynchronized.

为了履行其作为可靠且健壮协议的职责，TCP 内置了智能机制，使其能够检测并响应已建立连接期间可能出现的各种问题。其中最常见的问题之一是半开连接（half-open connection）。当由于某种问题，一台设备在另一台设备不知情的情况下关闭或中止了连接时，就会出现这种情况。这意味着一台设备仍处于 ESTABLISHED 状态，而另一台可能已处于 CLOSED（无连接）状态或其他某种过渡状态。例如，如果某台设备在连接期间发生软件崩溃并被重启，或者某种故障导致两台设备的状态失去同步，就可能发生这种情况。

To handle half-open connections and other problem situations, TCP includes a special reset function. A reset is a TCP segment that TCP sends with the RST flag set to 1 in its header. Generally speaking, the TCP software generates a reset whenever something unexpected happens. The following are some of the most common cases in which the TCP software generates a reset:

为了处理半开连接和其他异常情况，TCP 包含了一个特殊的复位（reset）功能。复位是指 TCP 发送的、头部中 RST 标志位设为 1 的 TCP 报文段。一般来说，每当发生意外情况时，TCP 软件就会生成一个复位报文段。以下是 TCP 软件生成复位的几种最常见情形：

- Receipt of any TCP segment from any device with which the device receiving the segment does not currently have a connection (other than a SYN requesting a new connection)
  收到来自当前并未与之建立连接的任何设备的 TCP 报文段（请求新建连接的 SYN 报文除外）。

- Receipt of a message with an invalid or incorrect Sequence Number or Acknowledgment Number field, indicating that the message may belong to a prior connection or is spurious in some other way
  收到“序列号”或“确认号”字段无效或不正确的报文，这表明该报文可能属于先前的连接，或者因其他原因属于伪造/异常报文。

- Receipt of a SYN message on a port where there is no process listening for connections
  在没有任何进程监听连接的端口上收到了 SYN 报文。

### Handling Reset Segments / 处理复位报文段

When a device receives a segment with the RST bit, it tells the other device to reset the connection so that the device can reestablish the connection. Like all segments, the reset itself must be checked to ensure that it is valid (by looking at the value of its Sequence Number field). This check prevents a spurious reset from shutting down a connection. Assuming the reset is valid, the handling of the message depends on the state of the device that receives it, as follows:

当设备收到带有 RST 位的报文段时，它意味着对方要求复位连接以便重新建立连接。与所有报文段一样，复位报文段本身也必须经过检查以确保其有效性（通过查看其“序列号”字段的值）。这项检查可以防止伪造的复位报文段错误地关闭连接。假设该复位报文段有效，对该报文的处理取决于接收设备当前所处的状态，具体如下：

- If the device is in the LISTEN state, it ignores the reset and remains in that state.
  如果设备处于 LISTEN（监听）状态，它会忽略该复位报文段并继续保持在该状态。

- If the device is in the SYN-RECEIVED state but was previously in the LISTEN state (which is the normal course of events for a server setting up a new connection), it returns to the LISTEN state.
  如果设备处于 SYN-RECEIVED 状态，但此前处于 LISTEN 状态（这是服务器建立新连接时的正常流程），它会返回到 LISTEN 状态。

- In any other situation, the reset causes the device to abort the connection and the device returns to the CLOSED state for that connection. The device will advise the higher-layer process that is using TCP that it has closed the connection.
  在任何其他情况下，该复位报文段都会导致设备中止连接，并使该连接返回到 CLOSED 状态。设备会通知正在使用 TCP 的上层进程连接已关闭。

> **KEY CONCEPT:** TCP includes a special connection reset feature that allows devices to deal with problem situations, such as half-open connections or the receipt of unexpected message types. To use the feature, the device detecting the problem sends a TCP segment with the RST (reset) flag set to 1. The receiving device either returns to the LISTEN state, if it was in the process of connection establishment, or closes the connection and returns to the CLOSED state pending a new session negotiation.
>
> **核心概念：** TCP 包含一项特殊的连接复位功能，使设备能够处理诸如半开连接或收到意外报文类型等异常情况。要使用该功能，检测到问题的设备会发送一个将 RST（复位）标志设为 1 的 TCP 报文段。接收设备如果正处于连接建立过程中，则返回 LISTEN 状态；否则就关闭连接并返回 CLOSED 状态，等待新的会话协商。

### Idle Connection Management and Keepalive Messages / 空闲连接管理与保活报文

One final connection management issue in TCP is how to handle an idle connection; that is, a TCP session that is active but that has no data being transmitted by either device for a prolonged period of time. The TCP standard specifies that the appropriate action to take in this situation is nothing. The reason is that, strictly speaking, there is no need to do anything to maintain an idle connection in TCP. The protocol is perfectly happy to allow both devices to stop transmitting for a very long period of time. Then it simply allows both devices to resume transmissions of data and acknowledgment segments when each one has data to send.

TCP 中最后一个连接管理问题是如何处理空闲连接，即处于活动状态但双方设备在很长一段时间内都没有传输任何数据的 TCP 会话。TCP 标准规定，在这种情况下应采取的恰当操作是什么都不做。原因在于，严格来说，在 TCP 中维持一个空闲连接不需要执行任何操作。该协议完全乐意允许双方设备在很长一段时间内停止传输，然后在各自有数据要发送时再直接恢复数据和确认报文段的传输。

However, in the same way that people become antsy when they are on a telephone call and don’t hear anything for a long time, some TCP implementors were concerned that an idle TCP connection might mean that something had broken the connection.

然而，就像人们在打电话时如果长时间听不到任何声音就会坐立不安一样，一些 TCP 实现者担心空闲的 TCP 连接可能意味着某种故障已经断开了该连接。

Thus, TCP software often includes an unofficial feature that allows a device with a TCP link to periodically send a null segment, which contains no data, to its peer on the connection. If the connection is still valid, the other device responds with a segment that contains an acknowledgment; if it is not, the other device will reply with a connection reset segment as I described earlier. These segments are sometimes called TCP keepalive messages, or just keepalives. They are analogous to Border Gateway Protocol (BGP) Keepalive messages (described in Chapter 40).

因此，TCP 软件通常包含一项非官方功能，允许拥有 TCP 链路的设备定期向连接上的对等体发送不包含任何数据的空报文段。如果连接仍然有效，对端设备会以包含确认的报文段响应；如果连接已失效，对端设备则会如前所述回复一个连接复位报文段。这类报文段有时被称为 TCP 保活（keepalive）报文，或简称 keepalives。它们类似于边界网关协议（BGP）的 Keepalive 报文（见第 40 章）。

The use of these messages is quite controversial, and therefore, not universal. Those who oppose using them argue that they are not really necessary, and that sending them represents a waste of internetwork bandwidth and a possible additional cost on metered links (those that charge for each datagram sent). Their key point is that if the connection is not presently being used, it doesn’t matter if it is still valid or not; as soon as the connection is used again, if it has broken, in the meantime, TCP can handle that using the reset function mentioned earlier.

这类报文的使用颇具争议，因此并不普遍。反对使用保活报文的人认为，它们实际上没有必要，发送它们不仅浪费互联网络带宽，还可能在按流量计费的链路（按发送的数据报数量收费）上产生额外费用。他们的核心观点是：如果连接当前并未在使用，那么它是否仍然有效根本无关紧要；一旦再次使用该连接时发现它在此期间已经断开，TCP 完全可以使用前面提到的复位功能加以处理。

Sending a keepalive message can, in theory, break a good TCP session unnecessarily. This may happen if the keepalive is sent during a time when there is an intermittent failure between the client and server. The failure might otherwise have corrected itself by the time the next piece of real data must be sent. In addition, some TCP implementations may not properly deal with the receipt of these segments.

从理论上讲，发送保活报文还可能不必要地中断一个原本正常的 TCP 会话。如果保活报文恰好在客户端与服务器之间出现间歇性故障时发出，就会发生这种情况；而原本等到下一条真实数据必须发送时，该故障可能早已自行恢复。此外，某些 TCP 实现可能无法正确处理收到的这些报文段。

Those in favor of using keepalives point out that each TCP connection consumes a certain amount of resources, and this can be an issue, especially for busy servers. If many clients connect to such a server and don’t terminate the TCP connection properly, the server may sit for a long time with an idle connection, using system memory and other resources that it could apply elsewhere.

支持使用保活报文的人则指出，每个 TCP 连接都会消耗一定量的资源，这对于繁忙的服务器来说尤为棘手。如果许多客户端连接到这样的服务器，却没有正确终止 TCP 连接，服务器就可能长时间维持着这些空闲连接，白白占用本可用于其他地方的系统内存和其他资源。

Since there is no wide acceptance on the use of this feature, devices implementing it include a way to disable it if necessary. Devices are also programmed so that they will not terminate a connection simply because they did not receive a response to a single keepalive message. They may terminate the connection if they do not receive a reply after several such messages have been sent over a period of time.

由于这一功能并未获得广泛认同，实现它的设备都会提供在必要时将其禁用的方法。设备在编程时也不会仅仅因为没有收到单个保活报文的响应就终止连接，而是在一段时间内连续发送多个此类报文仍未收到回复后，才可能终止该连接。

## TCP Connection Termination / TCP 连接终止

As the saying goes, all good things must come to an end, and so it is with TCP connections. The link between a pair of devices can remain open for a considerable period of time, assuming that a problem doesn’t force the device to abort the connection. Eventually, however, one or both of the processes in the connection will run out of data to send and will shut down the TCP session, or the user will instruct the device to shut down.

俗话说，天下没有不散的筵席，TCP 连接也是如此。假设没有发生迫使设备中止连接的故障，一对设备之间的链路可以保持开启相当长的时间。但最终，连接中的一方或双方进程会没有数据可发并关闭 TCP 会话，或者用户会指示设备关闭连接。

### Requirements and Issues In Connection Termination / 连接终止的要求与问题

Just as TCP follows an ordered sequence of operations in order to establish a connection, it also includes a specific procedure for terminating a connection. As with connection establishment, each of the devices moves from one state to the next in order to terminate the connection. This process is more complicated than you might imagine. In fact, an examination of the TCP FSM shows that there are more distinct states involved in shutting down a connection than in setting one up.

正如 TCP 遵循有序的操作序列来建立连接一样，它也包含一个用于终止连接的特定过程。与连接建立类似，双方设备为了终止连接也要从一个状态转换到下一个状态。这一过程比你想象的要复杂。事实上，查看 TCP 有限状态机（FSM）就会发现，关闭连接涉及的不同状态比建立连接时还要多。

The reason that connection termination is complex is that during normal operation, both devices are sending and receiving data simultaneously. Usually, connection termination begins with one device indicating to TCP that it wants to close the connection. The matching process on the other device may not be aware that its peer wants to end the connection at all. Several steps are required to ensure that both devices shut down the connection gracefully and that no data is lost in the process.

连接终止之所以复杂，是因为在正常运行期间，两台设备是在同时发送和接收数据的。通常，连接终止始于一台设备向 TCP 指示它想要关闭连接。另一台设备上对应的进程可能根本不知道其对端想要结束连接。因此，需要多个步骤来确保两台设备都能够优雅地关闭连接，并且在此过程中不会丢失任何数据。

Ultimately, shutting down a TCP connection requires the application processes on both ends of the connection to recognize that “the end is nigh” for the connection and that they should stop sending data. For this reason, connection termination is implemented so that each device terminates its end of the connection separately. The act of closing the connection by one device means that device will no longer send data, but can continue to receive it until the other device has decided to stop sending. This allows all data that is pending to be sent by both sides of the communication to be flushed before the connection is ended.

归根结底，关闭 TCP 连接需要连接两端的应用进程都意识到连接“大限将至”，并停止发送数据。因此，连接终止的实现方式是让每台设备各自独立地终止自己那一端的连接。某台设备关闭连接的行为意味着它不再发送数据，但仍可继续接收数据，直到另一台设备也决定停止发送。这使得通信双方所有待发送的数据都能在连接结束前全部发送完毕。

### Normal Connection Termination / 正常连接终止

In the normal case, each side terminates its end of the connection by sending a special message with the FIN (finish) bit set. The FIN message serves as a connection termination request to the other device, while also possibly carrying data like a regular segment. The device receiving the FIN responds with an acknowledgment to the FIN that indicates that it received the acknowledgment. Neither side considers the connection terminated until they both have sent a FIN and received an ACK, thereby finishing the shutdown procedure.

在正常情况下，双方各自通过发送一个设置了 FIN（结束）位的特殊报文来终止自己那一端的连接。FIN 报文作为向另一台设备发出的连接终止请求，同时也可以像普通报文段一样携带数据。收到 FIN 的设备会回复一个针对该 FIN 的确认报文，表明自己已经收到了该请求（注：原文此处误作 “received the acknowledgment”）。在双方都发送了 FIN 并收到了对应的 ACK、从而完成关闭过程之前，任何一方都不会认为连接已经终止。

Thus, termination isn’t a three-way handshake as with establishment. It is a pair of two-way handshakes. The states that the two devices in the connection move through during a normal connection shutdown are different because the device initiating the shutdown must behave differently than the one that receives the termination request. In particular, the TCP on the device receiving the initial termination request must inform its application process and wait for a signal that the process is ready to proceed. The initiating device doesn’t need to do this, since the application started the ball rolling in the first place.

因此，连接终止并不是像连接建立那样的三次握手，而是一对两次握手。在正常的连接关闭期间，连接中的两台设备所经历的状态各不相同，因为发起关闭的设备与收到终止请求的设备必须采取不同的行为。尤其是，收到初始终止请求的那台设备上的 TCP 必须通知其应用进程，并等待该进程发出准备继续关闭的信号。发起方设备则无需这样做，因为最初就是它的应用程序启动了关闭流程。

> **KEY CONCEPT:** A TCP connection is terminating using a special procedure by which each side independently closes its end of the link. The connection normally begins with one of the application processes signaling to its TCP layer that the session is no longer needed. That device sends a FIN message to tell the other device that it wants to end the connection, which the other device acknowledges. When the responding device is ready, it too sends a FIN that the other device acknowledges; after waiting a period of time for the device to receive the ACK, the device closes the session.
>
> **核心概念：** TCP 连接通过一种特殊过程来终止，双方各自独立关闭自己那一端的链路。连接终止通常始于其中一个应用进程向其 TCP 层发出信号，表明不再需要该会话。该设备随即发送一个 FIN 报文告知对方它想结束连接，对方则对此加以确认。当响应方设备准备就绪时，它也会发送一个 FIN 报文，并由另一方确认；在等待一段时间以确保对方收到该 ACK 后，设备便会关闭会话。

Table 47-4 describes in detail how the connection termination process works. You can also see the progression of states and messages exchanged in Figure 47-5. The table is adapted from Table 47-1, which describes the TCP FSM, but shows what happens for both the server and the client over time during connection shutdown. Either device can initiate connection termination; in this example, I am assuming the client does it. Each row shows the state each device begins in, what action it takes in that state, and what state it transitions to. I have also shown the send and receive stages of both of the steps for each of the client and server’s close operations.

表 47-4 详细描述了连接终止过程的运作方式。你也可以在图 47-5 中看到状态演进与交换的报文。该表改编自描述 TCP 有限状态机（FSM）的表 47-1，但它展示了在连接关闭期间服务器与客户端双方随时间发生的变化。任意一方设备都可以发起连接终止；在本例中，我假设由客户端发起。每一行都显示了每台设备的起始状态、在该状态下采取的动作以及转换到的目标状态。我还展示了客户端和服务器各自关闭操作中两个步骤的发送与接收阶段。

![Table 47-4](images/table_47_4.png)

![Figure 47-5: TCP connection termination procedure — This diagram shows the conventional termination procedure for a TCP session, with one device initiating termination and the other responding. In this case, the client initiates; it sends a FIN, which the server acknowledges. The server waits for the server process to be ready to close and then sends its FIN, which the client acknowledges. The client waits for a period of time in order to ensure that the device receives its ACK, before proceeding to the CLOSED state. / 图 47-5：TCP 连接终止过程——该图展示了 TCP 会话的常规终止过程，由一台设备发起终止，另一台设备进行响应。在此例中，由客户端发起；它发送一个 FIN，服务器对其进行确认。服务器等待其服务进程准备好关闭后，再发送自己的 FIN，客户端对其进行确认。客户端在进入 CLOSED 状态之前会等待一段时间，以确保对方收到了自己的 ACK。](images/fig_47_5.png)

The device receiving the initial FIN may have to wait a fairly long time (in networking terms) in the CLOSE-WAIT state for the application it is serving to indicate that it is ready to shut down. TCP cannot make any assumptions about how long this will take. During this period of time, the server in the previous example may continue sending data, and the client will receive it. However, the client will not send data to the server.

收到初始 FIN 的设备可能需要在 CLOSE-WAIT 状态下等待相当长的时间（按网络时间尺度衡量），直到它所服务的应用程序表明已经准备好关闭。TCP 无法对这一过程需要多长时间做任何假设。在此期间，前面例子中的服务器可以继续发送数据，客户端也会接收这些数据；但客户端不会再向服务器发送数据。

Eventually, the second device (the server in the example) will send a FIN to close its end of the connection. The device that originally initiated the close (the client) will send an ACK for this FIN. However, the client cannot immediately go to the CLOSED state right after sending that ACK because it must allow time for the ACK to travel to the server. Normally, this will be quick, but delays might slow it down somewhat.

最终，第二台设备（示例中的服务器）会发送一个 FIN 来关闭自己那一端的连接。最初发起关闭的设备（客户端）会针对该 FIN 发送一个 ACK。不过，客户端不能在发送该 ACK 后立即进入 CLOSED 状态，因为它必须留出时间让该 ACK 传输到服务器。通常这会很快，但网络延迟可能会使其稍有减慢。

### The TIME-WAIT State / TIME-WAIT 状态

The TIME-WAIT state is required for two main reasons:

TIME-WAIT 状态的存在主要基于两个原因：

- To provide enough time to ensure that the other device receives the ACK, and to retransmit it if it is lost
  提供足够的时间以确保对端设备收到该 ACK，并在其丢失时进行重传。

- To provide a buffering period between the end of this connection and any subsequent ones. If not for this period, it is possible that packets from different connections could be mixed, thereby creating confusion.
  在当前连接结束与任何后续连接之间提供一个缓冲期。如果没有这一缓冲期，来自不同连接的数据包就有可能相互混淆，从而造成混乱。

The standard specifies that the client should wait double a particular length of time, called the maximum segment lifetime (MSL), before closing the connection. The TCP standard defines MSL as being a value of 120 seconds (2 minutes). In modern networks, this is an eternity, so TCP allows implementations to choose a lower value if it believes that will lead to better operation.

标准规定，客户端在关闭连接之前应等待某个特定时长的两倍，该时长称为最大报文段生存时间（MSL）。TCP 标准将 MSL 定义为 120 秒（2 分钟）。在现代网络中，这简直是一段漫长得像永恒一样的时间，因此 TCP 允许实现方案在认为能够带来更好运行效果时选择更小的值。

### Simultaneous Connection Termination / 同时连接终止

Just as it is possible to change the normal connection establishment process if two devices decide to actively open a connection to each other, it is also possible for two devices to try to terminate a connection simultaneously. This term simultaneously does not mean that they both decide to shut down at exactly the same time—variances in network delays mean nothing can be simultaneous on an internetwork anyway. It simply means that, in the previous example, the client decides to shut down and sends a FIN, but the server sends its own FIN before the client’s FIN shows up at the server. In that case, a different procedure is followed, as described in Table 47-5 and illustrated in Figure 47-6.

正如当两台设备决定主动彼此打开连接时，正常的连接建立过程会发生变化一样，两台设备也可能试图同时终止连接。这里的“同时”并不意味着它们在绝对相同的时刻决定关闭——网络延迟的差异意味着在互联网络上无论如何都不存在真正的“同时”。它只是意味着，在前面的例子中，客户端决定关闭并发送了 FIN，但在客户端的 FIN 到达服务器之前，服务器也发出了自己的 FIN。在这种情况下，需要遵循另一套不同的过程，如表 47-5 所述并在图 47-6 中所示。

![Figure 47-6: TCP simultaneous connection termination procedure — Under certain circumstances, both devices may decide to terminate a connection simultaneously, or nearly simultaneously. In this case, each sends a FIN and, before getting an ACK for it, receives the other device’s FIN. Each acknowledges the other’s FIN and waits for a period of time before closing the connection. Note the transition through the CLOSING state, which is used only as part of simultaneous termination. / 图 47-6：TCP 同时连接终止过程——在某些情况下，两台设备可能会同时或几乎同时决定终止连接。此时，双方各自发送一个 FIN，并在收到对应的 ACK 之前收到了对方的 FIN。双方各自确认对方的 FIN，并在关闭连接前等待一段时间。请注意图中经过 CLOSING 状态的转换，该状态仅在同时终止连接时使用。](images/fig_47_6.png)

![Table 47-5](images/table_47_5.png)

As you can see, the process is much more symmetric in this case, with both devices transitioning through the same states. In either case the end result is the same, with the connection in the CLOSED state—meaning no connection. Each TCP will make sure all outstanding data is sent to the application, sometimes referred to as an implied push (see the description of the push function in Chapter 48 for an explanation of this term). The TCBs established for the connection in both devices are destroyed when the connection is closed down.

正如你所见，这种情况下的过程要对称得多，两台设备会经历完全相同的状态转换。无论哪种情况，最终结果都是一样的，即连接进入 CLOSED 状态——意味着连接已不存在。双方 TCP 都会确保所有尚未交付的数据都发送给应用程序，这有时被称为隐式推送（implied push，该术语的解释见第 48 章中关于推送功能的描述）。当连接关闭时，两台设备中为该连接建立的传输控制块（TCB）都会被销毁。

> **KEY CONCEPT:** Just as two devices can simultaneously open a TCP session, they can terminate it simultaneously as well. In this case, a different state sequence is followed, with each device responding to the other’s FIN with an ACK, then waiting for receipt of its own ACK, and pausing for a period of time to ensure that the other device received its ACK before ending the connection.
>
> **核心概念：** 正如两台设备可以同时打开一个 TCP 会话一样，它们也可以同时终止会话。在这种情况下，双方会遵循不同的状态序列：每台设备先用 ACK 响应对方的 FIN，然后等待收到针对自己 FIN 的 ACK，并在结束连接前暂停一段时间以确保对方已收到其 ACK。

# Chapter 48: TCP Message Formatting and Data Transfer / 第 48 章：TCP 消息格式与数据传输

The previous chapter described how two devices using the Transmission Control Protocol (TCP) establish a TCP connection, as well as how that connection is managed and eventually terminated. While connections are a key part of how TCP works, they are really just a means to the ultimate end of the protocol: sending data. By employing the TCP sliding window mechanism, a special segment format, and several features, TCP devices are able to package and send data over the connection, enabling applications to communicate.

上一章描述了两台使用传输控制协议（TCP）的设备如何建立 TCP 连接，以及如何管理并最终终止该连接。虽然连接是 TCP 工作方式的关键部分，但它们实际上只是实现该协议最终目标的手段：发送数据。通过使用 TCP 滑动窗口机制、特殊的报文段格式以及若干特性，TCP 设备能够在连接上封装并发送数据，从而使应用程序之间能够进行通信。

This chapter describes the actual mechanism by which TCP messages are formatted and data is transferred between devices. I begin with a look at the important TCP segment format, which describes the fields in each TCP message and how they are used. Next, I provide a description of the method used to calculate the checksum in TCP (as well as UDP) messages, and explain the reason why a special pseudo header is used. Then I discuss the maximum segment size (MSS) parameter and its significance. Following that, I talk about exactly how the sliding window mechanism is used to transfer and acknowledge data. I conclude with a description of two special data transfer features: the push feature, for immediate data transfer, and the urgent feature for priority data transfer.

本章描述 TCP 消息格式化以及设备间数据传输的实际机制。我首先介绍重要的 TCP 报文段（segment）格式，说明每条 TCP 消息中的各个字段及其用途。接着，我将描述用于计算 TCP（以及 UDP）消息校验和的方法，并解释使用特殊伪首部（pseudo header）的原因。然后，我将讨论最大报文段长度（MSS）参数及其意义。此后，我会详细说明滑动窗口机制是如何用于传输和确认数据的。最后，我将介绍两个特殊的数据传输特性：用于立即传输数据的推送（push）特性，以及用于优先传输数据的紧急（urgent）特性。

> **BACKGROUND INFORMATION** This chapter assumes that you are already familiar with TCP concepts such as sequence numbers, segments, and the basics of the TCP sliding window mechanism. If you are not, read Chapter 46 before proceeding with this one.
>
> **背景信息** 本章假设你已经熟悉 TCP 的概念，例如序列号、报文段以及 TCP 滑动窗口机制的基础知识。如果还不熟悉，请在继续阅读本章之前先阅读第 46 章。

## TCP Message (Segment) Format / TCP 消息（报文段）格式

In the TCP overview in Chapter 45, I described one of the most interesting jobs that TCP performs: It allows an application to send data as an unstructured sequence of bytes, transparently packaging that data in distinct messages as required by the underlying protocol that TCP uses (normally IP, of course). TCP messages are called segments, the name referring to the fact that each is a portion of the overall data stream passing between the devices.

在第 45 章的 TCP 概述中，我描述了 TCP 执行的最有趣的任务之一：它允许应用程序以非结构化字节序列的形式发送数据，并根据 TCP 所依赖的底层协议（当然通常是 IP）的要求，将这些数据透明地封装成独立的消息。TCP 消息被称为报文段（segment），这一名称指明了每个报文段都是设备之间传递的整个数据流的一部分。

TCP segments are very much jack-of-all-trade messages—they are flexible and serve a variety of purposes. A single field format is used for all segments, with a number of header fields that implement the many functions and features for which TCP is responsible. One of the most notable characteristics of TCP segments is that they are designed to carry both control information and data simultaneously. This reduces the number of segments sent, since a segment can perform more than one function.

TCP 报文段非常像是“多面手”消息——它们非常灵活，能够服务于多种用途。所有报文段都使用单一的字段格式，其中包含多个首部字段，用来实现 TCP 所负责的众多功能和特性。TCP 报文段最显著的特点之一是它们被设计为可以同时携带控制信息和数据。这减少了需要发送的报文段数量，因为一个报文段就可以执行多项功能。

For example, there is no need to send separate acknowledgments in TCP, because each TCP message includes a field for an acknowledgment byte number. Similarly, one can request that a connection be closed while sending data in the same message. The nature of each TCP segment is indicated through the use of several special control bits. More than one bit can be sent to allow a segment to perform multiple functions, such as when a bit is used to specify an initial sequence number (ISN) and acknowledge receipt of another such segment at the same time.

例如，在 TCP 中不需要单独发送确认消息，因为每条 TCP 消息都包含一个用于存放确认字节号的字段。同样，也可以在发送数据的同一条消息中请求关闭连接。每个 TCP 报文段的性质是通过若干个特殊的控制位（control bit）来指示的。可以同时置位多个控制位，使一个报文段执行多种功能，例如在指定初始序列号（ISN）的同时确认收到了另一个此类报文段。

The price we pay for this flexibility is that the TCP header is large: 20 bytes for regular segments and more for those carrying options. This is one of the reasons why some protocols prefer to use the User Datagram Protocol (UDP) if they don’t need TCP’s features. The TCP header fields are used for the following general purposes:

为这种灵活性付出的代价是 TCP 首部比较庞大：常规报文段的首部为 20 字节，携带选项的报文段则更长。这也是为什么一些不需要 TCP 特性的协议更倾向于使用用户数据报协议（UDP）的原因之一。TCP 首部字段用于以下一般目的：

- **Process Addressing** The processes on the source and destination devices are identified using port numbers.
- **进程寻址（Process Addressing）**：使用端口号来标识源设备和目的设备上的进程。

- **Implementing the Sliding Window System** Sequence Number, Acknowledgment Number, and Window Size fields implement the TCP sliding window system (discussed in the “TCP Sliding Window Data Transfer and Acknowledgment Mechanics” section later in this chapter).
- **实现滑动窗口机制（Implementing the Sliding Window System）**：Sequence Number（序列号）、Acknowledgment Number（确认号）和 Window Size（窗口大小）字段共同实现 TCP 滑动窗口机制（将在本章后面的“TCP 滑动窗口数据传输与确认机制”一节中讨论）。

- **Setting Control Bits and Fields** These are special bits that implement various control functions and fields that carry pointers and other data needed for them.
- **设置控制位与相关字段（Setting Control Bits and Fields）**：这些是实现各种控制功能的特殊比特位，以及携带这些功能所需指针和其他数据的字段。

- **Carrying Data** The Data field carries the actual bytes of data being sent between devices.
- **携带数据（Carrying Data）**：Data（数据）字段携带在设备之间实际发送的数据字节。

- **Performing Miscellaneous Functions** These include a checksum for data protection and options for connection setup.
- **执行其他杂项功能（Performing Miscellaneous Functions）**：包括用于数据保护的校验和以及用于连接建立的选项。

The format for TCP messages (segments) is described fully in Tables 48-1 through 48-3 and illustrated in Figure 48-1.

TCP 消息（报文段）的格式在表 48-1 至表 48-3 中有完整描述，并由图 48-1 进行图示说明。

![Table 48-1](images/table_48_1.png)

![Table 48-2](images/table_48_2.png)

![Figure 48-1: TCP segment format / 图 48-1：TCP 报文段格式](images/fig_48_1.png)

![Table 48-3](images/table_48_3.png)

Table 48-4 shows the main options currently defined for TCP.

表 48-4 列出了目前为 TCP 定义的主要选项。

![Table 48-4](images/table_48_4.png)

The table does not include every TCP option; it just shows the basic ones defined in RFC 793 and a few others that are interesting and correspond to features described elsewhere in this book. Note that most options are sent only in connection request (SYN) segments. This includes the Maximum Segment Size, Window Scale, Selective Acknowledgment Permitted, and Alternate Checksum Request options. In contrast, the Selective Acknowledgment and Alternate Checksum options appear in regular data segments when they are used.

该表并未包含每一个 TCP 选项；它仅列出了 RFC 793 中定义的基本选项，以及另外几个与本书其他部分所述特性相对应的有趣选项。请注意，大多数选项仅在连接请求（SYN）报文段中发送，包括最大报文段长度（Maximum Segment Size）、窗口扩大因子（Window Scale）、允许选择性确认（Selective Acknowledgment Permitted）以及备选校验和请求（Alternate Checksum Request）选项。相比之下，选择性确认（Selective Acknowledgment）和备选校验和（Alternate Checksum）选项在使用时会出现在常规数据报文段中。

## TCP Checksum Calculation and the TCP Pseudo Header / TCP 校验和计算与 TCP 伪首部

TCP is designed to provide reliable data transfer between a pair of devices on an IP internetwork. Much of the effort required to ensure reliable delivery of data segments is focused on the problem of ensuring that data is not lost in transit. But there’s another important critical impediment to the safe transmission of data: the risk of errors being introduced into a TCP segment during its travel across the internetwork.

TCP 旨在为 IP 互连网络上的一对设备提供可靠的数据传输。为确保数据报文段可靠交付而付出的大部分努力，都集中在确保数据不会在传输途中丢失这一问题上。但是，安全传输数据还有另一个极其关键的障碍：TCP 报文段在穿越互连网络时可能会引入差错的风险。

### Detecting Transmission Errors Using Checksums / 使用校验和检测传输差错

If the data gets where it needs to go but is corrupted, and we do not detect the corruption, this is in some ways worse than it never showing up at all. To provide basic protection against errors in transmission, TCP includes a 16-bit Checksum field in its header. The idea behind a checksum is very straightforward: Take a string of data bytes and add them all together, then send this sum with the data stream and have the receiver check the sum. In TCP, the device sending the segment uses a special algorithm to calculate this checksum. The recipient then employs the same algorithm to check the data it received and ensure that there were no errors.

如果数据到达了目的地但已经损坏，而我们又没有检测到这种损坏，这在某种程度上比数据根本没有到达还要糟糕。为了提供针对传输差错的基本保护，TCP 在其首部中包含了一个 16 位的 Checksum（校验和）字段。校验和背后的思想非常直观：取一串数据字节并将它们全部相加，然后把这个总和随数据流一起发送，并让接收方检查这个总和。在 TCP 中，发送报文段的设备使用一种专门的算法来计算该校验和；接收方随后采用相同的算法来检查收到的数据，以确保没有发生差错。

The checksum calculation used by TCP is a bit different than a regular checksum algorithm. A conventional checksum is performed over all the bytes that the checksum is intended to protect, and it can detect most bit errors in any of those fields. The designers of TCP wanted this bit-error protection, but they also wanted protection against other types of problems. To this end, a change was made in how the TCP checksum is computed. This special TCP checksum algorithm was eventually also adopted for use by UDP; see Chapter 44.

TCP 所使用的校验和计算方法与常规校验和算法略有不同。传统校验和是对该校验和旨在保护的所有字节进行计算，它可以检测出任何这些字段中的绝大多数比特差错。TCP 的设计者既想要这种比特差错保护，也想要针对其他类型问题的保护。为此，他们对 TCP 校验和的计算方式做了一项改动。这种特殊的 TCP 校验和算法后来也被 UDP 所采用；参见第 44 章。

### Increasing the Scope of Detected Errors: The TCP Pseudo Header / 扩大差错检测范围：TCP 伪首部

Instead of computing the checksum over only the actual data fields of the TCP segment, a 12-byte TCP pseudo header is created prior to checksum calculation. This header contains important information taken from fields in both the TCP header and the Internet Protocol (IP) datagram into which the TCP segment will be encapsulated (see Chapter 21 for a description of the IP datagram format). The TCP pseudo header has the format described in Table 48-5 and illustrated in Figure 48-2.

TCP 并非仅对报文段的实际数据字段计算校验和，而是在计算校验和之前先创建一个 12 字节的 TCP 伪首部（pseudo header）。该首部包含来自 TCP 首部以及将要封装该 TCP 报文段的网际协议（IP）数据报（参见第 21 章关于 IP 数据报格式的说明）中相关字段的重要信息。TCP 伪首部的格式如表 48-5 所述，并由图 48-2 进行图示说明。

![Table 48-5](images/table_48_5.png)

![Figure 48-2: TCP pseudo header for checksum calculation / 图 48-2：用于校验和计算的 TCP 伪首部](images/fig_48_2.png)

Once this 96-bit header has been formed, it is placed in a buffer, followed by the TCP segment itself. Then the checksum is computed over the entire set of data (pseudo header plus TCP segment). The value of the checksum is placed in the Checksum field of the TCP header, and the pseudo header is discarded; it is not an actual part of the TCP segment and is not transmitted. This process is illustrated in Figure 48-3.

一旦形成这个 96 位的首部，就会将它放入一个缓冲区中，后面紧跟着 TCP 报文段本身。然后对整组数据（伪首部加上 TCP 报文段）计算校验和。所得校验和的值被放入 TCP 首部的 Checksum 字段中，随后伪首部被丢弃；它并不是 TCP 报文段的实际组成部分，不会被发送出去。这一过程如图 48-3 所示。

> **NOTE** The Checksum field is itself part of the TCP header and thus one of the fields over which the checksum is calculated, creating a “chicken-and-egg” situation of sorts. This field is assumed to be all zeros during calculation of the checksum.
>
> **注意** Checksum 字段本身也是 TCP 首部的一部分，因此也是参与校验和计算的字段之一，这就造成了一种类似于“先有鸡还是先有蛋”的问题。在计算校验和期间，假定该字段全部为 0。

When the TCP segment arrives at its destination, the receiving TCP software performs the same calculation. It forms the pseudo header, prepends it to the actual TCP segment, and then performs the checksum (setting the Checksum field to zero for the calculation as before). If there is a mismatch between its calculation and the value the source device put in the Checksum field, this indicates that an error of some sort occurred, and the segment is normally discarded.

当 TCP 报文段到达目的地时，接收方的 TCP 软件会执行相同的计算。它构建伪首部，将其附加到实际 TCP 报文段的前面，然后计算校验和（与前面一样，在计算时将 Checksum 字段置为 0）。如果其计算结果与源设备放入 Checksum 字段中的值不匹配，则表明发生了某种差错，该报文段通常会被丢弃。

![Figure 48-3: TCP header checksum calculation. To calculate the TCP segment header’s Checksum field, the TCP pseudo header is first constructed and placed, logically, before the TCP segment. The checksum is then calculated over both the pseudo header and the TCP segment. The pseudo header is then discarded. / 图 48-3：TCP 首部校验和计算。为计算 TCP 报文段首部的 Checksum 字段，首先构建 TCP 伪首部并在逻辑上将其置于 TCP 报文段之前，然后对伪首部和 TCP 报文段一起计算校验和，最后将伪首部丢弃。](images/fig_48_3.png)

### Advantages of the Pseudo Header Method / 伪首部方法的优势

So, why bother with this pseudo header? The source and destination devices both compute the checksum using the fields in this pseudo header. This means that if, for any reason, the two devices don’t use the same values for the pseudo header, the checksum will fail. When we consider what’s in the header, we find that this means the checksum now protects against not just errors in the TCP segment fields, but also against the following problems:

那么，为什么要费事使用这个伪首部呢？因为源设备和目的设备都使用该伪首部中的字段来计算校验和。这意味着，如果出于任何原因，两台设备对伪首部使用的值不一致，校验和就会失败。看看伪首部里包含的内容，我们就会发现校验和现在不仅能防范 TCP 报文段字段中的差错，还能防范以下问题：

- **Incorrect Segment Delivery** If there is a mismatch in the Destination Address between what the source specified and what the destination that received the segment used, the checksum will fail. The same will happen if the Source Address does not match.
- **报文段交付错误（Incorrect Segment Delivery）**：如果源设备指定的目的地址与接收该报文段的目的设备使用的地址不匹配，校验和就会失败。源地址不匹配时也会发生同样的情况。

- **Incorrect Protocol** If a datagram is routed to TCP that actually belongs to a different protocol for whatever reason, this can be immediately detected.
- **协议错误（Incorrect Protocol）**：如果出于某种原因，一个实际上属于其他协议的数据报被路由给了 TCP，这种情况可以立即被检测到。

- **Incorrect Segment Length** If part of the TCP segment has been omitted by accident, the lengths the source and destination used won’t match, and the checksum will fail.
- **报文段长度错误（Incorrect Segment Length）**：如果 TCP 报文段的某一部分被意外遗漏，源设备和目的设备使用的长度将不匹配，校验和就会失败。

What’s clever about the pseudo header is that by using it for the checksum calculation, we can provide this protection without actually needing to send the fields in the pseudo header itself. This eliminates duplicating the IP fields used in the pseudo header within the TCP header, which would be redundant and wasteful of bandwidth. The drawback of the pseudo header method is that it makes checksum calculation take more time and effort (though this is not much of an issue today).

伪首部的高明之处在于，通过在校验和计算中使用它，我们无需实际发送伪首部本身包含的字段就能提供这种保护。这避免了在 TCP 首部中重复存放伪首部所使用的 IP 字段，否则会造成冗余并浪费带宽。伪首部方法的缺点是使校验和计算需要耗费更多时间和精力（尽管在今天这已算不上什么大问题）。

> **KEY CONCEPT** TCP checksums are computed over not just the TCP segment, but also over a TCP pseudo header that contains the length of the TCP segment as well as the IP Source Address, Destination Address, and Protocol fields. Since these fields are part of the checksum, if the segment is received by the wrong device or has the incorrect Protocol field or segment length, it will be rejected. The technique is clever because the checksum can provide this protection, even though the pseudo header itself is not actually transmitted.
>
> **核心概念** TCP 校验和不仅对 TCP 报文段进行计算，还要对包含 TCP 报文段长度以及 IP 源地址、目的地址和协议字段的 TCP 伪首部进行计算。由于这些字段是校验和计算的一部分，如果报文段被错误的设备接收，或者具有错误的协议字段或报文段长度，它就会被拒绝。这一技术的巧妙之处在于，即使伪首部本身并没有实际传输，校验和也能提供这种保护。

In the context of today’s modern, high-speed, highly reliable networks, the use of the pseudo header sometimes seems archaic. How likely is it that a datagram will be delivered to the wrong address? Not very. At the time TCP was created, however, there was significant concern that there might not be proper end-to-end checking of the delivery of datagrams at the IP level. Including IP information in the TCP checksum was seen as a useful additional level of protection.

在当今现代、高速、高可靠的网络背景下，使用伪首部有时似乎显得有些过时。一个数据报被交付到错误地址的可能性有多大？非常小。然而，在 TCP 诞生之初，人们非常担心在 IP 层可能缺乏对数据报交付的恰当端到端检查。因此，在 TCP 校验和中纳入 IP 信息被视为一层很有用的额外保护。

> **NOTE** There is one interesting implication of the TCP pseudo header: It violates the architectural layering principles that the designers of TCP sought to respect in splitting up TCP and IP. For the checksum, TCP must know IP information that technically it shouldn’t know. TCP checksum calculation requires, for example, that the protocol number from the IP header be given to the TCP layer on the receiving device from the IP datagram that carried the segment. The TCP pseudo header is a good example of a case where strict layering was eschewed in favor of practicality.
>
> **注意** TCP 伪首部有一个有趣的含义：它违背了 TCP 设计者在划分 TCP 和 IP 时力图遵守的体系结构分层原则。为了计算校验和，TCP 必须了解从技术上讲它本不应该知道的 IP 信息。例如，TCP 校验和计算要求接收设备上的 IP 层将承载该报文段的 IP 数据报首部中的协议号传递给 TCP 层。TCP 伪首部是出于实用性考虑而舍弃严格分层的一个典型例子。

TCP also supports an optional method of having two devices agree on an alternative checksum algorithm. This must be negotiated during connection establishment.

TCP 还支持一种可选方法，允许两台设备协商采用备选的校验和算法。这必须在连接建立期间进行协商。

## TCP Maximum Segment Size (MSS) / TCP 最大报文段长度（MSS）

TCP segments are the messages that carry data between TCP devices. The Data field is where the actual data being transmitted is carried, and since the length of the Data field in TCP is variable, this raises an interesting question: How much data should we put into each segment? TCP accepts data as a constant stream from the applications that use it, which means that it must decide how many bytes to put into each message that it sends.

TCP 报文段是在 TCP 设备之间携带数据的消息。Data 字段是存放实际传输数据的地方，而由于 TCP 中 Data 字段的长度是可变的，这就引出了一个有趣的问题：我们应该在每个报文段中放入多少数据？TCP 从使用它的应用程序那里以连续数据流的形式接收数据，这意味着它必须决定在每条发出的消息中放入多少字节。

A primary determinant of how much data to send in a segment is the current status of the sliding window mechanism on the part of the receiver. When Device A receives a TCP segment from Device B, it examines the value of the Window field to know the limit on how much data Device B is allowing Device A to send in its next segment. (This process is described in the “TCP Sliding Window Data Transfer and Acknowledgment Mechanics” section later in this chapter.) There are also important issues in the selection and adjustment of window size that impact the operation of the TCP system as a whole, which are discussed in Chapter 46.

决定一个报文段中发送多少数据的主要因素是接收方滑动窗口机制的当前状态。当设备 A 收到来自设备 B 的 TCP 报文段时，它会检查 Window 字段的值，以了解设备 B 允许设备 A 在下一个报文段中发送的数据上限。（这一过程将在本章后面的“TCP 滑动窗口数据传输与确认机制”一节中描述。）此外，窗口大小的选择与调整还涉及影响整个 TCP 系统运行的重要问题，这些问题已在第 46 章中讨论。

In addition to the dictates of the current window size, each TCP device also has associated with it a ceiling on TCP size—a segment size that will never be exceeded, regardless of how large the current window is. This is called the maximum segment size (MSS). When deciding how much data to put into a segment, each device in the TCP connection will choose the amount based on the current window size, in conjunction with the various algorithms described in Chapter 46, but it will never be so large that the amount of data exceeds the MSS of the device to which it is sending.

除了当前窗口大小的限制之外，每台 TCP 设备还关联着一个 TCP 长度上限——无论当前窗口有多大，都绝不会超过的报文段大小。这称为最大报文段长度（MSS）。在决定一个报文段中放入多少数据时，TCP 连接中的每台设备都会根据当前窗口大小并结合第 46 章描述的各种算法来选择数据量，但该数据量绝不会大到超过对端设备的 MSS。

> **NOTE** The name maximum segment size is misleading. The value actually refers to the maximum amount of data that a segment can hold. It does not include the TCP headers. So if the MSS is 100, the actual maximum segment size could be 120 (for a regular TCP header) or larger (if the segment includes TCP options).
>
> **注意** “最大报文段长度”这个名称容易引起误解。该值实际上指的是一个报文段所能容纳的最大数据量，并不包括 TCP 首部。因此，如果 MSS 为 100，那么实际的报文段最大长度可能是 120（对于常规 TCP 首部），或者更大（如果报文段包含 TCP 选项）。

### MSS Selection / MSS 的选择

The selection of the MSS is based on the need to balance various competing performance and implementation issues in the transmission of data on TCP/IP networks. The main TCP standard, RFC 793, doesn’t say much about MSS, so there was potential for confusion about how the parameter should be used. RFC 879 was published a couple of years after the TCP standard to clarify this parameter and the issues surrounding it.

MSS 的选择基于在 TCP/IP 网络数据传输中平衡各种相互竞争的性能与实现问题的需要。主要的 TCP 标准 RFC 793 对 MSS 着墨不多，因此人们对于如何使用该参数可能会产生混淆。在 TCP 标准发布几年后，RFC 879 得以发布，专门用来澄清该参数及其相关问题。

Some issues with the MSS are fairly mundane; for example, certain devices are limited in the amount of space they have for buffers to hold TCP segments, and therefore may wish to limit segment size to a relatively small value. In general, though, the MSS must be chosen by balancing two competing performance issues:

关于 MSS 的某些问题相当寻常；例如，某些设备用于存放 TCP 报文段的缓冲区空间有限，因此可能希望将报文段大小限制在相对较小的值。不过，总体而言，选择 MSS 必须平衡两个相互竞争的性能问题：

- **Overhead Management** The TCP header takes up 20 bytes of data (or more if options are used); the IP header also uses 20 or more bytes. This means that between them, a minimum of 40 bytes is needed for headers, and all of that is nondata overhead. If we set the MSS too low, this results in very inefficient use of bandwidth. For example, if we set it to 40 bytes, a maximum of 50 percent of each segment could actually be data; the rest would just be headers. Many segment datagrams would be even worse in terms of efficiency.
- **开销管理（Overhead Management）**：TCP 首部占用 20 字节（如果使用选项则更多）；IP 首部也占用 20 字节或更多。这意味着两者加起来至少需要 40 字节用于首部，而这些都是非数据开销。如果我们将 MSS 设置得过低，会导致带宽利用率非常低下。例如，如果将其设为 40 字节，那么每个报文段最多只有 50% 真正是数据，其余全都是首部。许多报文段数据报在效率上甚至会更糟。

- **IP Fragmentation** TCP segments will be packaged into IP datagrams. As you saw in Chapter 22, datagrams have their own size limit issues: the matter of the maximum transmission unit (MTU) of an underlying network. If a TCP segment is too large, it will lead to an IP datagram that is too large to be sent without fragmentation. Fragmentation reduces efficiency and increases the chances of part of a TCP segment being lost, resulting in the entire segment needing to be retransmitted.
- **IP 分片（IP Fragmentation）**：TCP 报文段会被封装进 IP 数据报。正如你在第 22 章中看到的，数据报也有自己的大小限制问题：底层网络的最大传输单元（MTU）。如果 TCP 报文段过大，就会导致 IP 数据报过大而无法在不分片的情况下发送。分片会降低效率，并增加 TCP 报文段的一部分丢失的概率，从而导致整个报文段都需要重传。

### TCP Default MSS / TCP 默认 MSS

The solution to the two competing issues of overhead management and IP fragmentation was to establish a default MSS for TCP that was as large as possible, while avoiding fragmentation for most transmitted segments. This was computed by starting with the minimum MTU for IP networks of 576 bytes. All networks are required to be able to handle an IP datagram of this size without fragmenting. From this number, we subtract 20 bytes for the TCP header and 20 bytes for the IP header, leaving 536 bytes. This is the standard MSS for TCP.

解决开销管理与 IP 分片这两个相互竞争问题的方案，是为 TCP 设定一个尽可能大、同时又能避免大多数所传报文段发生分片的默认 MSS。这一数值的计算方式是：从 IP 网络的最小 MTU（576 字节）开始——所有网络都必须能够不分片地处理这一大小的 IP 数据报——从中减去 20 字节的 TCP 首部和 20 字节的 IP 首部，剩下 536 字节。这就是 TCP 的标准默认 MSS。

> **KEY CONCEPT** TCP is designed to restrict the size of the segments it sends to a certain maximum limit, to reduce the likelihood that segments will need to be fragmented for transmission at the IP level. The TCP maximum segment size (MSS) specifies the maximum number of bytes in the TCP segment’s Data field, regardless of any other factors that influence segment size. The default MSS for TCP is 536 bytes, which is calculated by starting with the minimum IP MTU of 576 bytes and subtracting 20 bytes each for the IP and TCP headers.
>
> **核心概念** TCP 被设计为将其发送的报文段大小限制在一定的最大范围内，以降低报文段在 IP 层传输时需要进行分片的可能性。TCP 最大报文段长度（MSS）规定了 TCP 报文段 Data 字段中的最大字节数，而不论还有哪些其他因素影响报文段大小。TCP 的默认 MSS 为 536 字节，它是由最小 IP MTU（576 字节）分别减去 20 字节的 IP 首部和 20 字节的 TCP 首部计算得出的。

The selection of this MSS value was a compromise of sorts. It means that most TCP segments will be sent unfragmented across an IP internetwork. However, if any TCP or IP options are used, the minimum MTU of 576 bytes will be exceeded, and fragmentation will occur. Still, it makes more sense to allow some segments to be fragmented, rather than use a much smaller MSS to ensure that none are ever fragmented. If we chose, say, an MSS of 400 bytes, we would probably never have fragmentation, but we would lower the data/header ratio from 536:40 (93 percent data) to 400:40 (91 percent data) for all segments.

选择这一 MSS 值在某种程度上是一种折中。它意味着大多数 TCP 报文段都可以不分片地穿越 IP 互连网络。然而，如果使用了任何 TCP 或 IP 选项，就会超过 576 字节的最小 MTU，从而发生分片。尽管如此，允许部分报文段分片，也比为了确保绝不分片而使用一个更小的 MSS 更有意义。如果我们选择比方说 400 字节的 MSS，可能永远不会发生分片，但会把所有报文段的数据/首部占比从 536:40（约 93% 为数据）降低到 400:40（约 91% 为数据）。

### Nondefault MSS Value Specification / 非默认 MSS 值的指定

Naturally, there will be cases where the default MSS is not ideal. TCP provides a means for a device to specify that the MSS it wants to use is either smaller or larger than the default value of 536 bytes. A device can inform the other device of the MSS it wants to use through parameter exchange during the connection establishment process. A device that chooses to do so includes in its SYN message the TCP option called, appropriately, Maximum Segment Size. The other device receives this option and records the MSS for the connection. Each device can specify the MSS it wants for the segments it receives independently.

当然，也会存在默认 MSS 并不理想的情况。TCP 提供了一种方法，使设备能够指定它希望使用的 MSS 小于或大于默认值 536 字节。设备可以在连接建立过程中的参数交换阶段，将自己希望使用的 MSS 告知对方设备。选择这样做的设备会在其 SYN 消息中包含一个恰如其分地称为“Maximum Segment Size”（最大报文段长度）的 TCP 选项。另一台设备收到该选项后，会记录该连接所使用的 MSS。每台设备都可以独立地为自己所接收的报文段指定所需的 MSS。

> **NOTE** The exchange of MSS values during setup is sometimes called MSS negotiation. This is actually a misleading term, because it implies that the two devices must agree on a common MSS value, which is not the case. The MSS value used by each may be different, and there is no negotiation at all.
>
> **注意** 连接建立期间交换 MSS 值的过程有时被称为“MSS 协商”。这实际上是一个容易引起误解的术语，因为它暗示两台设备必须就一个共同的 MSS 值达成一致，而事实并非如此。双方各自使用的 MSS 值可以不同，这里根本不存在协商。

Devices may wish to use a larger MSS if they know that the MTUs of the networks the segments will pass over are larger than the IP minimum of 576 bytes. This is most commonly the case when large amounts of data are sent on a local network. The process of MTU path discovery, as described in Chapter 22, is used to determine the appropriate MSS. Devices might use a smaller MSS if they know that TCP segments use a particular optional feature that would consistently increase the size of the IP header, such as when the segments employ IPsec for security (see Chapter 29).

如果设备知道报文段将要经过的网络的 MTU 大于 IP 最小值 576 字节，它们可能希望使用更大的 MSS。这种情况最常见于在局域网上发送大量数据时。如第 22 章所述，路径 MTU 发现（MTU path discovery）过程用于确定合适的 MSS。而如果设备知道 TCP 报文段使用了某个会持续增加 IP 首部长度的可选特性（例如当报文段采用 IPsec 实现安全性时，参见第 29 章），它们则可能会使用较小的 MSS。

> **KEY CONCEPT** Devices can indicate that they wish to use a different MSS value from the default by including a Maximum Segment Size option in the SYN message they use to establish a connection. Each device in the connection may use a different MSS value.
>
> **核心概念** 设备可以通过在建立连接时使用的 SYN 消息中包含 Maximum Segment Size 选项，来表明自己希望使用不同于默认值的 MSS。连接中的每台设备可以使用不同的 MSS 值。

## TCP Sliding Window Data Transfer and Acknowledgment Mechanics / TCP 滑动窗口数据传输与确认机制

The TCP connection establishment process is employed by a pair of devices to create a TCP connection between them. Once all the setup is done—transmission control blocks (TCBs) have been set up, parameters have been exchanged, and so forth—the devices are ready to get down to the business of transferring data.

一对设备通过 TCP 连接建立过程在彼此之间创建一条 TCP 连接。一旦所有设置工作完成——传输控制块（TCB）已建立、参数已交换等等——设备就准备好开始正式传输数据了。

The sending of data between TCP devices on a connection is accomplished using the sliding window system we explored in Chapter 46. Here, we will take a more detailed look at exactly how sliding windows are implemented to allow data to be sent and received. For ease of explanation, we’ll assume that our connection is between a client and a server—this is easier than the whole “Device A/Device B” business.

连接上的 TCP 设备之间的数据发送是使用我们在第 46 章探讨过的滑动窗口机制完成的。在这里，我们将更详细地了解滑动窗口究竟是如何实现以支持数据发送和接收的。为了便于说明，我们假设连接建立在客户端和服务器之间——这比一直说“设备 A/设备 B”更容易理解。

### Sliding Window Transmit and Receive Categories / 滑动窗口的发送与接收类别

Each of the two devices on a connection must keep track of the data it is sending, as well as the data it is receiving from the other device. This is done by conceptually dividing the bytes into categories. For data being transmitted, there are four transmit categories:

连接上的两台设备都必须跟踪自己正在发送的数据以及从对方设备接收的数据。这是通过在概念上将字节划分为不同类别来实现的。对于正在发送的数据，有四个发送类别：

- **Transmit Category 1** Bytes sent and acknowledged
- **发送类别 1**：已发送并已确认的字节

- **Transmit Category 2** Bytes sent but not yet acknowledged
- **发送类别 2**：已发送但尚未确认的字节

- **Transmit Category 3** Bytes not yet sent for which recipient is ready
- **发送类别 3**：尚未发送但接收方已准备就绪的字节

- **Transmit Category 4** Bytes not yet sent for which recipient is not ready
- **发送类别 4**：尚未发送且接收方尚未准备就绪的字节

For data being received, there is no need to separate into “received and acknowledged” and “received and unacknowledged,” the way the transmitter separates its first two categories into “sent and acknowledged” and “sent but not yet acknowledged.” The reason is that the transmitter must wait for acknowledgment of each transmission, but the receiver doesn’t need acknowledgment that it received something. Thus, one receive category corresponds to Transmit Categories 1 and 2, while the other two correspond to Transmit Category 3 and Transmit Category 4, respectively, for a total of three receive categories. To help make more clear how the categories relate, I number them as follows:

对于正在接收的数据，不需要像发送方将前两个类别区分为“已发送并已确认”和“已发送但尚未确认”那样，去区分“已接收并已确认”和“已接收但未确认”。原因是发送方必须等待每次传输的确认，而接收方不需要别人再向它确认自己已经收到了数据。因此，一个接收类别就对应于发送类别 1 和发送类别 2，另外两个则分别对应于发送类别 3 和发送类别 4，总共构成三个接收类别。为了更清楚地展示这些类别之间的对应关系，我将它们编号如下：

- **Receive Category 1+2** Bytes received and acknowledged. This is the receiver’s complement to Transmit Categories 1 and 2.
- **接收类别 1+2**：已接收并已确认的字节。这是接收方与发送类别 1 和 2 相对应的部分。

- **Receive Category 3** Bytes not yet received for which recipient is ready. This is the receiver’s complement to Transmit Category 3.
- **接收类别 3**：尚未接收但接收方已准备就绪的字节。这是接收方与发送类别 3 相对应的部分。

- **Receive Category 4** Bytes not yet received for which recipient is not ready. This is the receiver’s complement to Transmit Category 4.
- **接收类别 4**：尚未接收且接收方尚未准备就绪的字节。这是接收方与发送类别 4 相对应的部分。

### Send (SND) and Receive (RCV) Pointers / 发送（SND）指针与接收（RCV）指针

Both the client and server must keep track of both streams being sent over the connection. This is done using a set of special variables called pointers, which carve the byte stream into the categories described in the previous section.

客户端和服务器都必须跟踪通过连接发送的两个方向的数据流。这是通过使用一组名为指针（pointer）的特殊变量来实现的，它们将字节流划分为上一节所述的各类别。

The four transmit categories are divided using three send (SND) pointers. Two of the pointers are absolute (refer to a specific sequence number), and one is an offset that is added to one of the absolute pointers, as follows:

四个发送类别使用三个发送（SND）指针进行划分。其中两个指针是绝对指针（指向某个具体的序列号），另一个是偏移量（需要加到其中一个绝对指针上），具体如下：

- **Send Unacknowledged (SND.UNA)** The sequence number of the first byte of data that has been sent but not yet acknowledged. This marks the first byte of Transmit Category 2; all previous sequence numbers refer to bytes in Transmit Category 1.
- **已发送未确认（SND.UNA）**：已发送但尚未确认的第一个数据字节的序列号。它标记了发送类别 2 的第一个字节；此前的所有序列号都属于发送类别 1。

- **Send Next (SND.NXT)** The sequence number of the next byte of data to be sent to the other device (the server, in this case). This marks the first byte of Transmit Category 3.
- **下一个发送（SND.NXT）**：将要发送给对方设备（本例中为服务器）的下一个数据字节的序列号。它标记了发送类别 3 的第一个字节。

- **Send Window (SND.WND)** The size of the send window. Recall that the window specifies the total number of bytes that any device may have outstanding (unacknowledged) at any one time. Thus, adding the sequence number of the first unacknowledged byte (SND.UNA) and the send window (SND.WND) marks the first byte of Transmit Category 4.
- **发送窗口（SND.WND）**：发送窗口的大小。回想一下，窗口规定了任何设备在任意时刻允许处于未确认状态的总字节数。因此，将第一个未确认字节的序列号（SND.UNA）加上发送窗口（SND.WND），即可标记发送类别 4 的第一个字节。

Another way of looking at these pointers is how they indicate the number of bytes a transmitting device can send at any point in time—that is, the number of bytes in Transmit Category 3. The start of Transmit Category 3 is marked by SND.NXT. The end is marked by the first byte of Transmit Category 4, given by SND.UNA+SND.WND. Thus, the number of bytes in Transmit Category 3 is given by the following formula:

看待这些指针的另一种方式是看它们如何指示发送设备在任意时刻还能发送多少字节——即发送类别 3 中的字节数。发送类别 3 的起始位置由 SND.NXT 标记，其结束位置由发送类别 4 的第一个字节（即 SND.UNA+SND.WND）标记。因此，发送类别 3 中的字节数由以下公式给出：

SND.UNA + SND.WND − SND.NXT

This is called the usable window, since it indicates how many bytes the transmitter can use at any point in time. When data is acknowledged, this causes bytes to move from Transmit Category 2 to Transmit Category 1, by increasing the value of SND.UNA. Assuming that the send window size doesn’t change, this causes the window to slide to the right, permitting more data to be sent. Figure 48-4 illustrates the SND pointers.

这称为可用窗口（usable window），因为它表明了发送方在任意时刻还可以使用的字节数。当数据被确认时，SND.UNA 的值会增大，从而使字节从发送类别 2 移入发送类别 1。假设发送窗口大小不变，这会使窗口向右滑动，从而允许发送更多数据。图 48-4 展示了 SND 指针。

> **KEY CONCEPT** The TCP sliding windows scheme uses three pointers that keep track of which bytes are in each of the four transmit categories. SND.UNA points to the first unacknowledged byte and indicates the start of Transmit Category 2; SND.NXT points to the next byte of data to be sent and marks the start of Transmit Category 3. SND.WND contains the size of the send window; it is added to SND.NXT to mark the start of Transmit Category 4. Adding SND.WND to SND.UNA and then subtracting SND.NXT yields the current size of the usable transmit window.
>
> **核心概念** TCP 滑动窗口方案使用三个指针来跟踪哪些字节属于四个发送类别中的哪一类。SND.UNA 指向第一个未确认字节并指示发送类别 2 的开始；SND.NXT 指向下一个待发送数据字节并标记发送类别 3 的开始；SND.WND 包含发送窗口的大小（注：正文此处明确为加到 SND.UNA 上以标记发送类别 4 的开始）。将 SND.WND 加到 SND.UNA 上再减去 SND.NXT，即可得到当前可用发送窗口的大小。

![Figure 48-4: TCP transmission categories, send window, and pointers. This diagram is the same as Figure 46-6 (in Chapter 46), but shows the TCP send pointers. SND.UNA points to the start of Transmit Category 2, SND.NXT points to the start of Transmit Category 3, and SND.WND is the size of the send window. The size of the usable window (the hatched rectangle) can be calculated as shown from those three pointers. / 图 48-4：TCP 发送类别、发送窗口与指针。此图与第 46 章中的图 46-6 相同，但展示了 TCP 发送指针。SND.UNA 指向发送类别 2 的开始，SND.NXT 指向发送类别 3 的开始，SND.WND 是发送窗口的大小。可用窗口（阴影矩形）的大小可以如上图所示通过这三个指针计算得出。](images/fig_48_4.png)

The three receive categories are divided using two pointers:

三个接收类别使用两个指针进行划分：

- **Receive Next (RCV.NXT)** The sequence number of the next byte of data that is expected from the other device. This marks the first byte in Receive Category 3. All previous sequence numbers refer to bytes already received and acknowledged, in Receive Categories 1 and 2.
- **下一个接收（RCV.NXT）**：期望从对方设备接收的下一个数据字节的序列号。它标记了接收类别 3 的第一个字节。此前的所有序列号都指代已经接收并确认的字节，属于接收类别 1 和 2。

- **Receive Window (RCV.WND)** The size of the receive window advertised to the other device. This refers to the number of bytes the device is willing to accept at one time from its peer, which is usually the size of the buffer allocated for receiving data for this connection. When added to the RCV.NXT pointer, this pointer marks the first byte of Receive Category 4.
- **接收窗口（RCV.WND）**：向对方设备通告的接收窗口大小。它指的是该设备一次愿意从对等体接收的字节数，通常等于为该连接分配的接收缓冲区大小。将该指针加到 RCV.NXT 上即可标记接收类别 4 的第一个字节。

The receive categories and pointers are illustrated in Figure 48-5.

接收类别与指针如图 48-5 所示。

The SND and RCV pointers are complementary, just as the categories are, with each device managing both the sending of its data and receiving of data from its peer. Assuming we have a client and a server, the relationship between these pointers is as follows:

正如类别之间互补一样，SND 指针和 RCV 指针也是互补的，每台设备都同时管理着自己数据的发送和来自对等体数据的接收。假设我们有一台客户端和一台服务器，这些指针之间的关系如下：

- **Client** The SND pointers keep track of the client’s outgoing data stream; the RCV pointers refer to the data coming in from the server. The client’s SND categories correspond to the server’s RCV categories.
- **客户端**：SND 指针跟踪客户端的出站数据流；RCV 指针指代从服务器传入的数据。客户端的 SND 类别与服务器的 RCV 类别相对应。

- **Server** The SND pointers keep track of the server’s outgoing data stream; the RCV pointers refer to the data being received from the client. The server’s SND categories correspond to the client’s RCV categories.
- **服务器**：SND 指针跟踪服务器的出站数据流；RCV 指针指代从客户端接收的数据。服务器的 SND 类别与客户端的 RCV 类别相对应。

![Figure 48-5: TCP receive categories and pointers. This diagram is the complement of Figure 48-4, showing how the categories are set up for the receiving device. Categories 1 and 2 have been combined since there is no differentiation between “received and unacknowledged” and “received and acknowledged.” This example shows the state of the receiving device prior to receipt of the 14 bytes that in Figure 48-4 have already been sent. / 图 48-5：TCP 接收类别与指针。此图与图 48-4 互补，展示了接收设备的类别设置方式。由于不需要区分“已接收但未确认”和“已接收并已确认”，类别 1 和类别 2 已合并。此例展示了接收设备在收到图 48-4 中已发出的那 14 个字节之前的状态。](images/fig_48_5.png)

> **KEY CONCEPT** A set of receive (RCV) pointers is maintained by each device. These receive pointers are the complement of the send (SND) pointers. A device’s send pointers keep track of its outgoing data, and its receive pointers keep track of the incoming data. The two receive pointers are RCV.NXT, which indicates the number of the next byte of data expected from the other device, and RCV.WND, which is the size of the receive window for that device. The RCV.WND of one device equals the SND.WND of the other device on the connection.
>
> **核心概念** 每台设备都维护着一组接收（RCV）指针，它们是发送（SND）指针的互补部分。设备的发送指针跟踪其出站数据，接收指针跟踪其入站数据。两个接收指针分别是：RCV.NXT（指示期望从对方设备收到的下一个数据字节编号）和 RCV.WND（该设备的接收窗口大小）。连接中一台设备的 RCV.WND 等于另一台设备的 SND.WND。

Since the SND and RCV values are complementary, the send window of one device is the receive window of the other, and vice versa. Note, however, that the values of the pointers do not always match exactly on the two devices, because at any given time, some bytes may be in transit between the two. Figure 48-5, for example, shows the receive pointers of the recipient prior to receiving bytes 32 to 45, which are shown in transit in Figure 48-4.

由于 SND 和 RCV 值是互补的，因此一台设备的发送窗口就是另一台设备的接收窗口，反之亦然。不过请注意，两台设备上的指针值并不总是完全匹配，因为在任何给定时刻，都可能有一些字节正在两者之间传输途中。例如，图 48-5 展示的是接收方在收到字节 32 至 45 之前的接收指针，而这些字节在图 48-4 中正处于传输途中。

### TCP Segment Fields Used to Exchange Pointer Information / 用于交换指针信息的 TCP 报文段字段

Both SND and RCV pointers are maintained in the TCB for the connection held by each device. As data is exchanged, the pointers are updated, and information about the state of the send and receive streams is exchanged using control fields in the TCP segment format. The following are the three most important TCP segment fields used to exchange pointer information:

SND 指针和 RCV 指针都维护在每台设备所持有的该连接的 TCB 中。随着数据交换的进行，指针会不断更新，而发送和接收数据流的状态信息则通过 TCP 报文段格式中的控制字段进行交换。以下是用于交换指针信息的三个最重要的 TCP 报文段字段：

- **Sequence Number** Identifies the sequence number of the first byte of data in the segment being transmitted. This will normally be equal to the value of the SND.UNA pointer at the time that data is sent.
- **序列号（Sequence Number）**：标识所传输报文段中第一个数据字节的序列号。它通常等于发送该数据时 SND.UNA 指针的值。

- **Acknowledgment Number** Acknowledges the receipt of data by specifying the sequence number that the sender of the segment expects in the segment recipient’s next transmission. This field will normally be equal to the RCV.NXT pointer of the device that sends it.
- **确认号（Acknowledgment Number）**：通过指定该报文段发送方在接收方下一次传输中期望收到的序列号，来确认数据的接收。该字段通常等于发送设备的 RCV.NXT 指针。

- **Window** The size of the receive window of the device sending the segment (and thus, the send window of the device receiving the segment).
- **窗口（Window）**：发送该报文段的设备的接收窗口大小（因此也是接收该报文段的设备的发送窗口大小）。

The Acknowledgment Number field is critical because a device uses this field to tell its peer which segments it has received. The system is cumulative. The Acknowledgment Number field says, “I have received all data bytes with sequence numbers less than this value.” This means if a client receives many segments of data from a server in rapid succession, it can acknowledge all of them using a single number, as long as they are contiguous. If they are not contiguous, then things get more complicated; see “TCP Noncontiguous Acknowledgment Handling and Selective Acknowledgment (SACK)” in Chapter 49.

确认号字段至关重要，因为设备正是利用它来告知对等体自己收到了哪些报文段。这一机制是累积确认（cumulative）的。确认号字段的意思是：“我已经收到了所有序列号小于此值的数据字节。”这意味着，如果客户端连续快速地从服务器收到多个数据报文段，只要它们是连续的，就可以只用一个数字将它们全部确认。如果它们不连续，情况就会变得更复杂；参见第 49 章的“TCP 非连续确认处理与选择性确认（SACK）”。

> **KEY CONCEPT** Three essential fields in the TCP segment format are used to implement the sliding windows system. The Sequence Number field indicates the number of the first byte of data being transmitted. The Acknowledgment Number is used to acknowledge data received by the device sending this segment. The Window field tells the recipient of the segment the size to which it should set its send window.
>
> **核心概念** TCP 报文段格式中有三个关键字段用于实现滑动窗口机制。Sequence Number 字段指示正在传输的第一个数据字节的编号；Acknowledgment Number 用于确认该报文段发送方已收到的数据；Window 字段则告诉该报文段的接收方应当将其发送窗口设置为多大。

### An Example of TCP Sliding Window Mechanics / TCP 滑动窗口机制示例

To see how all of this works, let’s consider an example of a client and server using a mythical file-retrieval protocol. This protocol specifies that the client sends a request and receives an immediate response from the server. The server then sends the file requested when it is ready.

为了看看这一切是如何运作的，让我们考虑一个客户端和服务器使用某个虚构文件检索协议的例子。该协议规定客户端发送请求，并立即收到服务器的响应；然后服务器在准备好时发送所请求的文件。

The two devices will first establish a connection and synchronize sequence numbers. For simplicity, let’s say the client uses an ISN of 0, and the server uses an ISN of 240. The server will send the client an ACK with an Acknowledgment Number of 1, indicating it is the sequence number it expects to receive next. Let’s say the server’s receive window size is set to 360, so this is the client’s send window size. The client will send its ACK with an Acknowledgment Number of 241. Let’s say its receive window size is 200 (and the server’s client window size is thus 200). Let’s assume that both devices maintain the same window size throughout the transaction. This won’t normally happen, especially if the devices are busy, but the example is complicated enough. Let’s also say the MSS is 536 bytes in both directions. This means that the MSS won’t affect the size of actual segments in this example (since the MSS is larger than the send window sizes for both devices).

两台设备首先会建立连接并同步序列号。为简单起见，假设客户端使用的初始序列号（ISN）为 0，服务器使用的 ISN 为 240。服务器会向客户端发送一个确认号为 1 的 ACK，表明 1 是它期望接下来收到的序列号。假设服务器的接收窗口大小设为 360，因此这就是客户端的发送窗口大小。客户端会发送确认号为 241 的 ACK。假设客户端的接收窗口大小为 200（因此服务器面向客户端的发送窗口大小也为 200）。我们假设在整个事务过程中两台设备都保持相同的窗口大小。实际情况通常不会如此（尤其当设备繁忙时），但这个例子已经足够复杂了。我们还假设两个方向的 MSS 均为 536 字节，这意味着在本例中 MSS 不会影响实际报文段的大小（因为 MSS 大于两台设备的发送窗口大小）。

We’ll follow a sample transaction to show how the send and receive pointers are created and changed as messages are exchanged between client and server. Table 48-6 describes the process in detail, showing for each step what the send and receive pointers are for both devices. It is rather large, so beware. The transaction is also graphically illustrated in Figures 48-6 and 48-7. Both illustrate the same exchange of messages, using the step numbers of Table 48-6, but from the perspective of one of the devices. Figure 48-6 shows the server’s send pointers and client’s receive pointers. Figure 48-7 shows the client’s send pointers and server’s receive pointers. (I would have put them all in one diagram, but they wouldn’t fit!)

我们将跟踪一个示例事务，展示随着客户端和服务器之间消息的交换，发送指针和接收指针是如何创建和变化的。表 48-6 详细描述了这一过程，并列出了每一步中两台设备的发送和接收指针。该表相当庞大，请注意查看。图 48-6 和图 48-7 也以图形方式说明了这一事务。两幅图使用表 48-6 的步骤编号展示了同一消息交换过程，但分别从其中一台设备的视角出发：图 48-6 显示服务器的发送指针和客户端的接收指针；图 48-7 显示客户端的发送指针和服务器的接收指针。（我本想把它们全放在一张图里，但实在放不下！）

![Table 48-6](images/table_48_6.png)

![Table 48-6 (continued)](images/table_48_6_cont.png)

![Figure 48-6: TCP transaction example showing the server’s send pointers. The transaction of Table 48-6 from the perspective of the server. See Figure 48-7 for the client’s pointers. / 图 48-6：展示服务器发送指针的 TCP 事务示例。从服务器视角呈现表 48-6 中的事务过程。客户端指针请参见图 48-7。](images/fig_48_6.png)

![Figure 48-7: TCP transaction example showing client’s send pointers. The transaction of Table 48-6 from the perspective of the client. See Figure 48-6 for the server’s pointers. / 图 48-7：展示客户端发送指针的 TCP 事务示例。从客户端视角呈现表 48-6 中的事务过程。服务器指针请参见图 48-6。](images/fig_48_7.png)

### Real-World Complications of the Sliding Window Mechanism / 滑动窗口机制在现实中的复杂情况

I’m sure the process outlined in the previous section seems rather complicated, but in fact, the example is highly simplified, to show you how the basic data transfer mechanism works without too much going on. Scary, isn’t it? A real-world connection would include several complications:

我相信上一节概述的过程看起来已经相当复杂了，但事实上，这个例子已经高度简化，以便在没有太多干扰的情况下向你展示基本的数据传输机制是如何工作的。听起来有点吓人，对吧？现实世界中的连接还会包含以下几个复杂情况：

- **Overlapping Transmissions** I intentionally showed only one request from the client and the response from the server. In reality, the client and server could be pumping many requests and responses at each other in rapid-fire succession. The client would be acknowledging segments received from the server with segments that themselves contained new requests, and so on.
- **重叠传输（Overlapping Transmissions）**：我有意只展示了来自客户端的一个请求和服务器的响应。在现实中，客户端和服务器可能会连续不断地快速互相发送许多请求和响应。客户端可能在包含新请求的报文段中同时确认收到的服务器报文段，依此类推。

- **Acknowledgment of Multiple Segments** I also didn’t show a case where two segments are received by a device and acknowledged with a single acknowledgment, although this can certainly happen. Suppose that, in the example, the two parts of the 280-byte file were sent at once and received by the client at the same time. The client would acknowledge both by sending a single segment with an Acknowledgment Number of 601. Remember that this field is a cumulative acknowledgment of all segments containing data through the number preceding it, so this would acknowledge all data up to byte 600.
- **多报文段合并确认（Acknowledgment of Multiple Segments）**：我也没有展示设备收到两个报文段并用单个确认来一并确认的情况，尽管这完全可能发生。假设在这个例子中，280 字节文件的两部分是一次性发出并被客户端同时收到的。客户端就会通过发送一条确认号为 601 的报文段来同时确认这两个部分。请记住，该字段是对之前所有字节编号的数据报文段的累积确认，因此这将确认直到字节 600 为止的所有数据。

- **Fluctuating Window Sizes for Flow Control** The window sizes in the example remained constant, but in a real connection, this will not always be the case. A very busy server may not be able to process and remove data from its buffer as fast as it acknowledges it. It may need to shrink its receive window to reduce the amount of data the client sends it, and then increase the window when more space becomes available. This is how TCP implements flow control, as you will see in the next chapter.
- **用于流量控制的动态窗口大小（Fluctuating Window Sizes for Flow Control）**：示例中的窗口大小保持不变，但在真实连接中情况并非总是如此。非常繁忙的服务器可能无法像确认数据那样快地处理并从缓冲区中移走数据。它可能需要缩小其接收窗口以减少客户端发来的数据量，然后在有更多可用空间时再增大窗口。正如你将在下一章看到的，TCP 正是通过这种方式实现流量控制的。

- **Lost Transmissions** In a real connection, some transmitted segments will be lost and need to be retransmitted. This is handled by TCP’s retransmission scheme (described in Chapter 49).
- **传输丢失（Lost Transmissions）**：在真实连接中，某些发出的报文段会丢失，需要重传。这由 TCP 的重传机制（第 49 章描述）处理。

- **Avoiding Small Window Problems** I hinted in the description of the example that we don’t necessarily always want to send data as fast as we can, to avoid sending a very small segment. The reason is that this can lead to performance degradation, including a phenomenon called silly window syndrome. This will also be explored in the next chapter, where we will see how handling it requires that we change the simple sliding windows scheme we examined so far.
- **避免小窗口问题（Avoiding Small Window Problems）**：我在示例描述中暗示过，为了避免发送非常小的报文段，我们并不一定总是想尽快把数据发出去。原因在于这会导致性能下降，包括一种称为“糊涂窗口综合征”（silly window syndrome）的现象。下一章也会探讨这一点，届时我们将看到处理它需要对目前为止研究的简单滑动窗口方案做出改变。

- **Congestion Handling and Avoidance** The basic sliding window mechanism has been changed over the years to avoid having TCP connections cause internetwork congestion and to have them handle congestion when it is detected. Congestion issues are discussed, as you may have guessed, in the next chapter.
- **拥塞处理与避免（Congestion Handling and Avoidance）**：多年来，基本的滑动窗口机制已经经过了改进，以避免 TCP 连接造成互连网络拥塞，并在检测到拥塞时能够妥善处理。正如你可能已经猜到的，拥塞问题将在下一章讨论。

## TCP Immediate Data Transfer: Push Function / TCP 立即数据传输：推送（Push）功能

The fact that TCP takes incoming data from a process as an unstructured stream of bytes gives it great flexibility in meeting the needs of most applications. There is no need for an application to create blocks or messages; it just sends the data to TCP when it is ready for transmission. For its part, TCP has no knowledge or interest in the meaning of the bytes of data in this stream. They are just bytes, and TCP sends them without any real concern for their structure or purpose.

TCP 从进程接收作为非结构化字节流传入的数据，这一事实使其在满足大多数应用程序需求方面具有极大的灵活性。应用程序不需要创建数据块或消息；只要准备好传输，它就把数据交给 TCP 即可。就 TCP 而言，它并不了解也并不关心该数据流中各个字节的含义。它们只是字节，TCP 发送它们时并不真正关心其结构或用途。

This has a couple of interesting effects on how applications work. One is that TCP does not provide any natural indication of the dividing point between pieces of data, such as database records or files. The application must take care of this. Another result of TCP’s byte orientation is that TCP cannot decide when to form a segment and send bytes between devices based on the contents of the data. TCP will generally accumulate data sent to it by an application process in a buffer. It chooses when and how to send data based solely on the sliding window system discussed in the previous section, in combination with logic that helps to ensure efficient operation of the protocol.

这对应用程序的工作方式产生了两个有趣的影响。一个是 TCP 不提供任何自然的方式来指示各块数据（例如数据库记录或文件）之间的分界点，应用程序必须自行处理。TCP 面向字节流的另一个结果是，它无法根据数据内容来决定何时组装报文段并在设备间发送字节。TCP 通常会将应用进程交给它的数据累积在一个缓冲区中，并完全依据上一节讨论的滑动窗口机制以及确保协议高效运行的逻辑，来决定何时以及如何发送数据。

This means that while an application can control the rate and timing with which it sends data to TCP, it cannot inherently control the timing with which TCP itself sends the data over the internetwork. Now, if we are sending a large file, for example, this isn’t a big problem. As long as we keep sending data, TCP will keep forwarding it over the internetwork. It’s generally fine in such a case to let TCP fill its internal transmit buffer with data and form a segment to be sent when TCP feels it is appropriate.

这意味着，虽然应用程序可以控制它将数据交给 TCP 的速率和时机，但它本身无法控制 TCP 将数据发送到互连网络上的时机。例如，如果我们在发送一个大文件，这并不是什么大问题。只要我们持续发送数据，TCP 就会持续在互连网络上转发它。在这种情况下，让 TCP 用数据填满内部发送缓冲区，并在 TCP 认为合适的时候组装并发送报文段，通常是完全没问题的。

However, there are situations where letting TCP accumulate data before transmitting it can cause serious application problems. The classic example of this is an interactive application such as the Telnet protocol (see Chapter 87). When you are using such a program, you want each keystroke to be sent immediately to the other application; you don’t want TCP to accumulate hundreds of keystrokes and then send them all at once. The latter may be more efficient, but it makes the application unusable, which is really putting the cart before the horse.

然而，在某些情况下，让 TCP 先累积数据再发送可能会导致严重的应用程序问题。最经典的例子是交互式应用程序，例如 Telnet 协议（参见第 87 章）。当你使用此类程序时，你希望每次按键都能立即发送到对端应用程序；你不会希望 TCP 累积几百次按键之后再一次性全发过去。后者或许效率更高，但它会让应用程序变得根本无法使用，这实在是本末倒置。

Even with a more mundane protocol that transfers files, there are many situations in which we need to say, “Send the data now.” For example, many protocols begin with a client sending a request to a server—like the hypothetical one in the preceding example or a request for a web page sent by a web browser. In that case, we want the client’s request sent immediately; we don’t want to wait until enough requests have been accumulated by TCP to fill an optimal-sized segment.

即使是更普通的文件传输协议，也有许多情况需要我们说：“现在就把数据发出去。”例如，许多协议都始于客户端向服务器发送请求——就像前面例子中的假设协议，或者 Web 浏览器发送的网页请求。在这种情况下，我们希望客户端的请求立即发出，而不是等到 TCP 累积了足够多的请求来填满一个最佳大小的报文段。

Naturally, the designers of TCP realized that we needed a way to handle these situations. When an application has data that it needs to have sent across the internetwork immediately, it sends the data to TCP, and then uses the TCP push function. This tells the sending TCP to immediately “push” all the data it has to the recipient’s TCP as soon as it is able to do so, without waiting for more data.

理所当然，TCP 的设计者意识到我们需要一种方法来处理这些情况。当应用程序有需要立即跨越互连网络发送的数据时，它将数据交给 TCP，然后调用 TCP 的推送（push）功能。这会告诉发送方 TCP：一旦条件允许，立即把当前拥有的所有数据“推送”给接收方 TCP，而不要等待更多数据。

When this function is invoked, TCP will create a segment (or segments) that contains all the data it has outstanding and then transmit it with the PSH control bit set to 1. The destination device’s TCP software, seeing this bit sent, will know that it should not just take the data in the segment it received and buffer it, but rather push it through directly to the application.

当调用此功能时，TCP 会创建一个（或多个）包含其所有待发数据的报文段，并将 PSH 控制位置为 1 后将其发出。目的设备的 TCP 软件看到该比特位被置位后，就知道不应只是将收到报文段中的数据存入缓冲区，而应直接将其推送交付给应用程序。

> **KEY CONCEPT** TCP includes a special push function to handle cases where data given to TCP needs to be sent immediately. An application can send data to its TCP software and indicate that it should be pushed. The segment will be sent right away rather than being buffered. The pushed segment’s PSH control bit will be set to 1 to tell the receiving TCP that it should immediately pass the data up to the receiving application.
>
> **核心概念** TCP 包含一个特殊的推送功能，用于处理交给 TCP 的数据需要立即发送的情况。应用程序可以将数据交给其 TCP 软件并指示应当将其推送。该报文段会被立即发送，而不会被缓冲。被推送报文段的 PSH 控制位会被置为 1，以通知接收方 TCP 应当立即将该数据向上传递给接收应用程序。

It’s important to realize that the push function only forces immediate delivery of data. It does not change the fact that TCP provides no boundaries between data elements. It may seem that an application could send one record of data and then push it to the recipient, then send the second record and push that, and so on. However, the application cannot assume that because it sets the PSH bit for each piece of data it gives to TCP, each piece of data will be in a single segment. It is possible that the first push may contain data given to TCP earlier that wasn’t yet transmitted, and it’s also possible that two records pushed in this manner may end up in the same segment anyway.

必须认识到，推送功能只强制数据立即交付，它并不会改变 TCP 不在数据元素之间提供边界这一事实。应用程序似乎可以先发送一条记录并推送给接收方，然后再发送第二条记录并推送，依此类推。但是，应用程序不能假设仅仅因为自己为交给 TCP 的每块数据都设置了 PSH 位，每块数据就会单独出现在一个报文段中。第一次推送有可能包含了更早之前交给 TCP 但尚未发出的其他数据；而以这种方式推送的两条记录，也有可能最终还是被放进了同一个报文段中。

## TCP Priority Data Transfer: Urgent Function / TCP 优先数据传输：紧急（Urgent）功能

As noted earlier, the fact that TCP treats data to be transmitted as just an unstructured stream of bytes has some important implications on how it is used. One aspect of this characteristic is that since TCP doesn’t understand the content of the data it sends, it normally treats all the data bytes in a stream as equals. The data is sent to TCP in a particular sequence, and it is transmitted in that same order. This makes TCP, in this regard, like those annoying voice mail systems that tell you not to hang up because they will answer calls in the order received.

如前所述，TCP 将待传输数据仅仅视为非结构化的字节流，这一事实对它的使用方式产生了一些重要影响。这一特性的一个方面是，由于 TCP 不理解所发数据的内容，它通常将流中的所有数据字节一视同仁。数据按特定顺序交给 TCP，并以相同顺序传输。在这方面，TCP 就像那些令人恼火的语音信箱系统，提醒你不要挂断，因为他们会按照来电顺序依次接听。

Of course, while waiting on hold is irritating, this first-in, first-out behavior is usually how we want TCP to operate. If we are transmitting a message or a file, we want to be able to give TCP the bytes that compose that file and have TCP transmit that data in the order we gave it. However, just as special circumstances can require the use of the push function described in the previous section, there are cases where we may not want to always send all data in the exact sequence it was given to TCP.

当然，虽然排队等待很烦人，但这种先进先出（FIFO）的行为通常正是我们希望 TCP 采用的工作方式。如果我们在传输一条消息或一个文件，我们希望把组成该文件的字节交给 TCP，并让 TCP 按照我们给出的顺序传输这些数据。然而，正如特殊情况可能需要使用上一节所述的推送功能一样，也有一些情况下我们并不希望总是严格按照交给 TCP 的先后顺序发送所有数据。

The most common example of this is when it is necessary to interrupt an application’s data transfer. Suppose we have an application that sends large files in both directions between two devices. The user of the application realizes that the wrong file is being transferred. When she tells the application to stop the file being sent, she wants this to be communicated to the other end of the TCP connection immediately. She doesn’t want the abort command to just be placed at the end of the line after the file she is trying to send!

最常见的例子是需要中断某个应用程序的数据传输。假设我们有一个在两台设备之间双向发送大文件的应用程序。该应用程序的用户意识到正在传输的是错误的文件。当她指示应用程序停止发送文件时，她希望这个指令能立即传达给 TCP 连接的另一端。她绝不希望这个中止（abort）命令被排在她正试图取消发送的那个文件的末尾！

TCP provides a means for a process to prioritize the sending of data in the form of its urgent function. To use it, the process that needs to send urgent data enables the function and sends the urgent data to its TCP layer. TCP then creates a special TCP segment that has the URG control bit set to 1. It also sets the Urgent Pointer field to an offset value that points to the last byte of urgent data in the segment. So, for example, if the segment contained 400 bytes of urgent data followed by 200 bytes of regular data, the URG bit would be set, and the Urgent Pointer field would have a value of 400.

TCP 以其紧急（urgent）功能的形式，为进程提供了一种优先发送数据的手段。要使用该功能，需要发送紧急数据的进程会启用它并将紧急数据交给 TCP 层。TCP 随后会创建一个特殊的 TCP 报文段，将其 URG 控制位置为 1，并将 Urgent Pointer（紧急指针）字段设置为一个指向该报文段中最后一个紧急数据字节的偏移值。例如，如果该报文段包含 400 字节的紧急数据，后面跟着 200 字节的常规数据，那么 URG 位将被置 1，而 Urgent Pointer 字段的值将为 400。

Upon receipt of a segment with the URG flag set to 1, the receiving device looks at the Urgent Pointer and from its value determines which data in the segment is urgent. It then forwards the urgent data to the process with an indication that the data is marked as urgent by the sender. The rest of the data in the segment is processed normally.

收到 URG 标志置为 1 的报文段后，接收设备会查看 Urgent Pointer，并根据其值确定报文段中的哪些数据是紧急数据。然后，它将这些紧急数据转发给对应进程，并标明这些数据已被发送方标记为紧急数据。报文段中的其余数据则按正常方式处理。

> **KEY CONCEPT** To deal with situations where a certain part of a data stream needs to be sent with a higher priority than the rest, TCP incorporates an urgent function. When critical data needs to be sent, the application signals this to its TCP layer, which transmits it with the URG bit set in the TCP segment, bypassing any lower-priority data that may have already been queued for transmission.
>
> **核心概念** 为了应对数据流中的某一部分需要比其余部分以更高优先级发送的情况，TCP 纳入了紧急功能。当需要发送关键数据时，应用程序会通知其 TCP 层，后者会在 TCP 报文段中将 URG 位置为 1 并进行传输，从而绕过可能已经排队等待传输的任何低优先级数据。

Since we typically want to send urgent data, well, urgently, it makes sense that when such data is given to TCP, the push function is usually also invoked. This ensures that the urgent data is sent as soon as possible by the transmitting TCP and also forwarded up the protocol stack right away by the receiving TCP. Again, we need to remember that this does not guarantee the contents of the urgent segment. Using the push function may mean the segment contains only urgent data with no regular data following, but again, an application cannot assume that this will always be the case.

既然我们通常希望“紧急地”发送紧急数据，那么当此类数据交给 TCP 时，通常也会同时调用推送功能，这是完全合情合理的。这确保了发送方 TCP 会尽快发出紧急数据，并且接收方 TCP 也会立即将其沿协议栈向上转发。同样，我们需要记住这并不能保证紧急报文段的具体内容。使用推送功能可能意味着该报文段只包含紧急数据，后面没有跟着常规数据，但应用程序同样不能假设情况总是如此。

# Chapter 49: TCP Reliability and Flow Control Features / 第 49 章：TCP 可靠性与流量控制特性

The main task of the Transmission Control Protocol (TCP) is simple: packaging and sending data. Of course, almost every protocol packages and sends data! What distinguishes TCP from these protocols is the sliding window mechanism we explored in the previous chapter, which controls the flow of data between devices. This system not only manages the basic data transfer process, but it also ensures that data is sent reliably and manages the flow of data between devices to transfer data efficiently, without either device sending data faster than the other can receive it.

传输控制协议（TCP）的主要任务很简单：打包并发送数据。当然，几乎所有协议都会打包并发送数据！将 TCP 与这些协议区分开来的，是我们在上一章中探讨的滑动窗口（sliding window）机制，它控制着设备之间的数据流动。这一系统不仅管理基本的数据传输过程，还确保数据能够可靠地发送，并管理设备之间的数据流以实现高效传输，防止任何一方发送数据的速度超过另一方的接收能力。

To enable TCP to provide the features and quality of data transfer that applications require, the protocol needed to be enhanced beyond the simplified data transfer mechanism we saw in preceding chapters. The developers needed to give extra “smarts” to the protocol to handle potential problems and make changes to the basic way that devices send data, to avoid inefficiencies that might otherwise have resulted.

为了使 TCP 能够提供应用程序所需的特性和数据传输质量，必须对前面章节中看到的简化数据传输机制进行增强。开发人员需要为协议赋予额外的“智能”，以处理潜在问题，并对设备发送数据的基本方式做出调整，从而避免原本可能出现的低效现象。

In this chapter, I describe how TCP ensures that devices on a TCP connection communicate in a reliable and efficient manner. I begin with an explanation of the basic method by which TCP detects lost segments and retransmits them. I discuss some of the issues associated with TCP’s acknowledgment scheme and an optional feature for improving its efficiency. I then describe the system by which TCP adjusts how long it will wait before deciding that a segment is lost. I discuss how the window size can be adjusted to implement flow control and some of the issues involved in window size management. This includes a look at the infamous “silly window syndrome” problem and special heuristics for addressing issues related to small window size that modify the basic sliding windows scheme. I conclude with a discussion of TCP’s mechanisms for handling and avoiding congestion.

在本章中，我将介绍 TCP 如何确保连接上的设备以可靠、高效的方式进行通信。我首先解释 TCP 检测丢失报文段并重传它们的基本方法。接着讨论与 TCP 确认方案相关的一些问题，以及用于提高其效率的一项可选特性。然后，我描述 TCP 如何调整在判定某个报文段丢失之前等待的时间长度。我还将讨论如何调整窗口大小以实现流量控制，以及窗口大小管理涉及的一些问题——包括臭名昭著的“糊涂窗口综合征（silly window syndrome）”问题，以及针对小窗口问题修改基本滑动窗口方案的特殊启发式方法。最后，我将讨论 TCP 用于处理和避免拥塞的机制。

> **BACKGROUND INFORMATION** This section assumes that you are already familiar with TCP sequence numbers and segments, and the basics of the TCP sliding window mechanism. It also assumes you have already read the section on TCP message formatting and data transfer. If not, you may want to review at least the section about TCP data transfer mechanics in Chapter 48. Several of the sections in this chapter extend that simplified discussion of TCP data transfer to show what happens in nonideal conditions.
>
> **背景信息**：本节假设你已经熟悉 TCP 序列号和报文段，以及 TCP 滑动窗口机制的基础知识，并且已经阅读了有关 TCP 报文格式和数据传输的内容。如果没有，建议你至少回顾一下第 48 章中关于 TCP 数据传输机制的部分。本章的多个小节将在那一简化讨论的基础上进行扩展，展示在非理想条件下会发生什么。

## TCP Segment Retransmission Timers and the Retransmission Queue / TCP 报文段重传定时器与重传队列

TCP’s basic data transfer and acknowledgment mechanism uses a set of variables maintained by each device to implement the sliding window system. These pointers keep track of the bytes of data sent and received by each device, as well as differentiating between acknowledged and unacknowledged transmissions. In the preceding chapter, I described this mechanism and gave a simplified example showing how a client and server use it for basic data transfer.

TCP 的基本数据传输和确认机制使用每台设备维护的一组变量来实现滑动窗口系统。这些指针跟踪每台设备已发送和已接收的数据字节，并区分已确认和未确认的传输。在上一章中，我介绍了这一机制，并给出了一个简化示例，展示客户端和服务器如何使用它进行基本数据传输。

One of the reasons why that example is simplified is that every segment that was transmitted by the server was received by the client and vice versa. It would be nice if we could always count on this happening, but as we know, in an Internet environment, this is not realistic. Due to any number of conditions—such as hardware failure, corruption of an Internet Protocol (IP) datagram, or router congestion—a TCP segment may be sent but never received. To qualify as a reliable transport protocol, TCP must be able to detect lost segments and retransmit them.

那个示例之所以被简化，原因之一是服务器发送的每个报文段都被客户端收到了，反之亦然。如果能一直指望这种情况发生当然很好，但众所周知，在互联网环境中这并不现实。由于多种原因——例如硬件故障、互联网协议（IP）数据报损坏或路由器拥塞——TCP 报文段可能在发送后从未被收到。要成为可靠的传输协议，TCP 必须能够检测丢失的报文段并重传它们。

### Managing Retransmissions Using the Retransmission Queue / 使用重传队列管理重传

The method for detecting lost segments and retransmitting them is conceptually simple. Each time we send a segment, we start a retransmission timer. This timer starts at a predetermined value and counts down over time. If the timer expires before an acknowledgment is received for the segment, we retransmit the segment.

检测丢失报文段并重传它们的方法在概念上很简单。每当我们发送一个报文段时，就启动一个重传定时器（retransmission timer）。该定时器从预定值开始随时间倒计时。如果在收到该报文段的确认之前定时器到期，我们就重传该报文段。

TCP uses this basic technique, but implements it in a slightly different way. The reason for this is the need to efficiently deal with many segments that may be unacknowledged at once, to ensure that they are each retransmitted at the appropriate time if needed. The TCP system works according to the following specific sequence.

TCP 采用了这一基本技术，但实现方式略有不同。原因是需要高效地处理可能同时处于未确认状态的多个报文段，以确保每个报文段在需要时都能在适当的时候重传。TCP 系统按以下特定顺序工作：

- **Placement on Retransmission Queue, Timer Start** As soon as a segment containing data is transmitted, a copy of the segment is placed in a data structure called the retransmission queue. A retransmission timer is started for the segment when it is placed on the queue. Thus, at some point, every segment is placed in this queue. The queue is kept sorted by the time remaining in the retransmission timer, so the TCP software can keep track of which timers have the least time remaining before they expire.

- **放入重传队列并启动定时器**：包含数据的报文段一经发送，其副本就会被放入名为“重传队列（retransmission queue）”的数据结构中，同时为该报文段启动一个重传定时器。因此，每个报文段在某一时刻都会被放入该队列。队列按重传定时器的剩余时间进行排序，这样 TCP 软件就能跟踪哪些定时器距离到期时间最短。

- **Acknowledgment Processing** If an acknowledgment is received for a segment before its timer expires, the segment is removed from the retransmission queue.

- **确认处理**：如果在某个报文段的定时器到期之前收到了针对它的确认，就将该报文段从重传队列中移除。

- **Retransmission Timeout** If an acknowledgment is not received before the timer for a segment expires, a retransmission timeout occurs, and the segment is automatically retransmitted.

- **重传超时**：如果在某个报文段的定时器到期之前未收到确认，就会发生重传超时（retransmission timeout），并自动重传该报文段。

Of course, we have no more guarantee that a retransmitted segment will be received than we had for the original segment. For this reason, after retransmitting a segment, it remains in the retransmission queue. The retransmission timer is reset, and the countdown begins again. If an acknowledgment is not received for the retransmission, the segment will be retransmitted again and the process repeated.

当然，我们并不能比原始报文段更有把握保证重传的报文段一定会被收到。因此，重传一个报文段后，它仍然保留在重传队列中。重传定时器被重置，倒计时重新开始。如果重传的报文段仍未收到确认，就会再次重传，如此循环往复。

Certain conditions may cause even repeated retransmissions of a segment to fail. We don’t want TCP to just keep retransmitting forever, so TCP will retransmit a lost segment only a certain number of times before concluding that there is a problem and terminating the connection.

某些情况可能导致即使反复重传某个报文段也会失败。我们不希望 TCP 永远不停地重传下去，因此 TCP 只会对丢失的报文段重传一定次数，之后便判定出现问题并终止连接。

> **KEY CONCEPT** To provide basic reliability for sent data, each device’s TCP implementation uses a retransmission queue. Each sent segment is placed in the queue and a retransmission timer started for it. When an acknowledgment is received for the data in the segment, it is removed from the retransmission queue. If the timer goes off before an acknowledgment is received, the segment is retransmitted and the timer restarted.
>
> **核心概念**：为了给已发送数据提供基本可靠性，每台设备的 TCP 实现都使用一个重传队列。每个已发送的报文段都被放入队列并启动重传定时器。当收到该报文段中数据的确认时，它会被从重传队列中移除。如果在收到确认之前定时器到期，该报文段就会被重传，并重新启动定时器。

### Recognizing When a Segment Is Fully Acknowledged / 识别报文段何时得到完全确认

But how do we know when a segment has been fully acknowledged? Retransmissions are handled on a segment basis, but TCP acknowledgments, as we have seen, are done on a cumulative basis using sequence numbers. Each time a segment is sent by Device A to Device B, Device B looks at the value of the Acknowledgment Number field in the segment. All bytes with sequence numbers lower than the value of this field have been received by Device A. Thus, a segment sent by Device B to Device A is considered acknowledged when all of the bytes that were sent in the segment have a lower sequence number than the latest Acknowledgment Number sent by Device B to Device A. This is determined by calculating the last sequence number of the segment using its first byte number (in the Sequence Number field) and length of the segment’s Data field.

但是，我们如何知道一个报文段何时得到了完全确认呢？重传是按报文段进行的，但正如我们所见，TCP 确认是基于序列号按累计（cumulative）方式进行的。每当设备 A 向设备 B 发送报文段时，设备 B 会查看该报文段中的确认号（Acknowledgment Number）字段的值。所有序列号低于该字段值的字节都已被设备 A 收到。因此，设备 B 发往设备 A 的某个报文段，只有在其发送的所有字节的序列号都低于设备 A 发回的最新确认号时，才被视为已确认。这可以通过使用该报文段的首字节编号（位于序列号字段中）及其数据字段的长度来计算该报文段的最后一个序列号来确定。（注：原文此处 “sent by Device B to Device A” 语义上应指设备 A 发回给设备 B 的确认号。）

> **KEY CONCEPT** TCP uses a cumulative acknowledgment system. The Acknowledgment Number field in a segment received by a device indicates that all bytes of data with sequence numbers less than that value have been successfully received by the other device. A segment is considered acknowledged when all of its bytes have been acknowledged; in other words, when an Acknowledgment Number containing a value larger than the sequence number of its last byte is received.
>
> **核心概念**：TCP 使用累计确认系统。设备收到的报文段中的确认号字段表明，另一台设备已经成功接收了所有序列号小于该值的数据字节。当某个报文段的所有字节都得到确认时——换句话说，当收到的确认号大于该报文段最后一个字节的序列号时——该报文段就被视为已确认。

Let’s use the example illustrated in Figure 49-1 to clarify how acknowledgments and retransmissions work in TCP. Suppose the server in a connection sends out four contiguous segments (numbered starting with 1 for clarity):

让我们用图 49-1 所示的示例来说明 TCP 中的确认和重传是如何工作的。假设某条连接中的服务器发送了四个连续的报文段（为清晰起见，从 1 开始编号）：

- **Segment 1** Sequence Number field is 1 and segment length is 80. So the last sequence number in Segment 1 is 80.

- **报文段 1**：序列号字段为 1，报文段长度为 80。因此报文段 1 的最后一个序列号是 80。

- **Segment 2** Sequence Number field is 81 and segment length is 120. The last sequence number in Segment 2 is 200.

- **报文段 2**：序列号字段为 81，报文段长度为 120。报文段 2 的最后一个序列号是 200。

- **Segment 3** Sequence Number field is 201 and segment length is 160. The last sequence number in Segment 3 is 360.

- **报文段 3**：序列号字段为 201，报文段长度为 160。报文段 3 的最后一个序列号是 360。

- **Segment 4** Sequence Number field is 361 and segment length is 140. The last sequence number in Segment 4 is 500.

- **报文段 4**：序列号字段为 361，报文段长度为 140。报文段 4 的最后一个序列号是 500。

Again, these segments can be sent one after the other, without needing to wait for each preceding transmission to be acknowledged. This is a major benefit of TCP’s sliding window mechanism.

同样，这些报文段可以一个接一个地连续发送，而无需等待前一个传输得到确认。这是 TCP 滑动窗口机制的一大优势。

Now let’s say the client receives the first two transmissions. It will send back an acknowledgment with an Acknowledgment Number field value of 201. This tells the server that the first two segments have been successfully received by the client; they will be removed from the retransmission queue (and the server’s send window will slide 200 bytes to the right). Segment 3 will remain on the retransmission queue until a segment with an Acknowledgment Number field value of 361 or higher is received; Segment 4 requires an acknowledgment value of 501 or greater.

现在假设客户端收到了前两个报文段。它将发回一条确认号字段值为 201 的确认。这告诉服务器，客户端已成功接收前两个报文段；它们将从重传队列中移除（同时服务器的发送窗口将向右滑动 200 字节）。报文段 3 将留在重传队列中，直到收到确认号字段值为 361 或更高的报文段；报文段 4 则需要 501 或更大的确认值。

Now, let’s further suppose in this example that Segment 3 gets lost in transit, but Segment 4 is received. The client will store Segment 4 in its receive buffer, but will not be able to acknowledge it, because of TCP’s cumulative acknowledgment system—acknowledging Segment 4 would imply receipt of Segment 3 as well, which never showed up. So, the client will need to wait for Segment 3. Eventually, the retransmission timer that the server started for Segment 3 will expire. The server will then retransmit Segment 3. It will be received by the client, which will then be able to acknowledge both Segments 3 and 4 to the server.

现在，让我们在这个示例中进一步假设报文段 3 在传输中丢失，但报文段 4 被收到了。客户端会把报文段 4 存放在接收缓冲区中，但由于 TCP 的累计确认系统，它无法确认报文段 4——确认报文段 4 意味着同时也收到了报文段 3，而报文段 3 从未出现。因此，客户端需要等待报文段 3。最终，服务器为报文段 3 启动的重传定时器会到期。服务器随后重传报文段 3。客户端收到后，就可以向服务器同时确认报文段 3 和报文段 4 了。

There’s another important issue here, however: How exactly should the server handle Segment 4? While the client is waiting for the missing Segment 3, the server is receiving no feedback, so it doesn’t know that Segment 3 is lost, and it also doesn’t know what happened to Segment 4 (or any subsequent transmissions). It is possible that the client has already received Segment 4 but just couldn’t acknowledge it. Then again, maybe Segment 4 got lost as well. Some implementations may choose to resend only Segment 3, while some may choose to resend both Segments 3 and 4. This is an important issue that we will discuss next.

然而，这里还有另一个重要问题：服务器究竟应该如何处理报文段 4？在客户端等待丢失的报文段 3 期间，服务器没有收到任何反馈，因此它不知道报文段 3 已经丢失，也不知道报文段 4（或任何后续传输）发生了什么。客户端可能已经收到了报文段 4，只是无法确认它；但也可能报文段 4 也丢失了。某些实现可能会选择只重发报文段 3，而另一些实现可能会选择同时重发报文段 3 和报文段 4。这是一个重要问题，我们接下来将进行讨论。

![Figure 49-1: TCP transaction example with retransmission / 图 49-1：带有重传的 TCP 传输示例](images/fig_49_1.png)

> **Figure 49-1:** This diagram illustrates a simple transaction and shows the server’s send pointers and client’s receive pointers. The server sends three segments to the client in rapid succession, setting a retransmission timer for each. Parts 1 and 2 are received, and the client sends an acknowledgment for them. Upon receipt of this ACK, Parts 1 and 2 are taken off the retransmission queue. However, Part 3 is lost in transit. When Part 4 is received, the client cannot acknowledge it; this would imply receipt of the missing Part 3. Eventually, the retransmission timer for Part 3 expires and it is retransmitted, at which time both Part 3 and Part 4 are acknowledged.
>
> **图 49-1**：该图展示了一次简单的传输，并显示了服务器的发送指针和客户端的接收指针。服务器快速连续地向客户端发送报文段，并为每个报文段设置重传定时器。第 1 部分和第 2 部分被收到，客户端为它们发送确认。收到该 ACK 后，第 1 部分和第 2 部分被移出重传队列。然而，第 3 部分在传输中丢失。当收到第 4 部分时，客户端无法确认它，因为这会暗示也收到了缺失的第 3 部分。最终，第 3 部分的重传定时器到期并被重传，此时第 3 部分和第 4 部分一同得到确认。（注：原文图注先写 “three segments”，后文对应四个部分。）

A final issue is what value we should use for the retransmission timer when we put a segment on the retransmission queue. If it is set too low, excessive retransmissions occur; if set too high, performance is reduced due to extraneous delays in resending lost segments. In fact, TCP cannot use a single number for this value. It must determine the value dynamically using a process called adaptive retransmission, which we will examine later in the chapter.

最后一个问题是，当我们将报文段放入重传队列时，应该为重传定时器使用什么值。如果设置得太低，就会发生过多的重传；如果设置得太高，则会因重发丢失报文段时的多余延迟而降低性能。事实上，TCP 不能为此使用一个单一的固定数值。它必须通过称为“自适应重传（adaptive retransmission）”的过程动态确定该值，我们将在本章稍后探讨这一机制。

## TCP Noncontiguous Acknowledgment Handling and Selective Acknowledgment (SACK) / TCP 非连续确认处理与选择性确认（SACK）

Computer science people sometimes use the term elegant to describe a simple but effective solution to a problem or need. I think the term applies fairly well to the cumulative acknowledgment method that is part of the TCP sliding window system. With a single number, returned in the Acknowledgment Number field of a TCP segment, the device sending the segment can acknowledge not just a single segment it has received from its connection peer, but possibly several of them. We saw how this works in the discussion of the fundamentals of sliding windows in Chapter 46, and again in the previous discussion of retransmissions.

计算机科学界人士有时会用“优雅（elegant）”一词来形容简单而有效的解决方案。我认为这个词非常适用于作为 TCP 滑动窗口系统一部分的累计确认方法。只需在 TCP 报文段的确认号字段中返回一个数字，发送该报文段的设备就可以同时确认从连接对端收到的不止一个、而可能是多个报文段。我们在第 46 章滑动窗口基础知识的讨论中，以及上一节重传的讨论中，都已经看到了这一机制是如何运作的。

Even the most elegant technique has certain weaknesses, however. In the case of the TCP acknowledgment system, it is the inability to effectively deal with the receipt of noncontiguous TCP segments. The Acknowledgment Number specifies that all sequence numbers lower than its value have been received by the device sending that number. If we receive bytes with sequence numbers in two noncontiguous ranges, there is no way to specify this with a single number.

然而，即使是最优雅的技术也存在某些缺陷。就 TCP 确认系统而言，它的缺陷在于无法有效处理非连续（noncontiguous）TCP 报文段的接收。确认号指定发送该编号的设备已经接收了所有低于该值的序列号。如果我们收到了位于两个不连续范围内的序列号字节，就无法用单一数字来表示这种情况。

This can lead to potentially serious performance problems, especially on internetworks that operate at high speed or over inherently unreliable physical networks. To see what the problem is, let’s go back to the example illustrated in Figure 49-1. There, the server sent four segments and received back an acknowledgment with an Acknowledgment Number value of 201. Segment 1 and Segment 2 were thus considered acknowledged. They would be removed from the retransmission queue, and this would also allow the server’s send window to slide 80+120 bytes to the right, allowing 200 more bytes of data to be sent.

这可能会导致潜在的严重性能问题，尤其是在高速运行的互连网络或本身不可靠的物理网络上。为了看清问题所在，让我们回到图 49-1 所示的示例。在那里，服务器发送了四个报文段，并收到了确认号值为 201 的确认。因此，报文段 1 和报文段 2 被视为已确认。它们会从重传队列中移除，同时这也允许服务器的发送窗口向右滑动 80+120 字节，从而可以再发送 200 字节的数据。

However, let’s again imagine that Segment 3, starting with sequence number 201, is somehow lost in transit. Since the client never receives this segment, it can never send back an acknowledgment with an Acknowledgment Number higher than 201. This causes the sliding window system to get stuck. The server can continue to send additional segments until it fills up the client’s receive window, but until the client sends another acknowledgment, the server’s send window will not slide.

但是，让我们再次设想，从序列号 201 开始的报文段 3 在传输中不知何故丢失了。由于客户端从未收到这个报文段，它就永远不能发回确认号高于 201 的确认。这导致滑动窗口系统陷入停滞。服务器可以继续发送其他报文段，直到填满客户端的接收窗口，但在客户端发送另一条确认之前，服务器的发送窗口不会滑动。

The other problem we saw is that if Segment 3 gets lost, the client has no way to tell the server that it has received any subsequent segments. It’s entirely possible that the client has received the server’s Segment 4 and later segments, until the window filled up. But the client can’t send an acknowledgment with a value of 501 to indicate receipt of Segment 4, because this implies receipt of Segment 3 as well.

我们看到的另一个问题是，如果报文段 3 丢失，客户端没有办法告诉服务器它已经收到了任何后续报文段。客户端完全有可能已经收到了服务器的报文段 4 及后续报文段，直到窗口被填满。但是客户端不能发送值为 501 的确认来表示收到报文段 4，因为这会暗示它也收到了报文段 3。

> **NOTE** In some cases, the client may still send an acknowledgment upon receipt of Segment 4, but containing only a repeated acknowledgment of the bytes up to the end of Segment 2. See the coverage of congestion avoidance later in this chapter for an explanation.
>
> **注意**：在某些情况下，客户端在收到报文段 4 后仍可能发送一条确认，但其中只包含针对直至报文段 2 末尾字节的重复确认。相关解释请参阅本章稍后关于拥塞避免的内容。

And here we see the drawback of the single-number, cumulative acknowledgment system of TCP. We could imagine a worst-case scenario, in which the server is told it has a window of 10,000 bytes, and sends 20 segments of 500 bytes each. The first segment is lost, and the other 19 are received. But since it is the first segment that never showed up, none of the other 19 segments can be acknowledged!

这里我们看到了 TCP 单数字累计确认系统的缺点。我们可以设想一个最坏的情况：服务器被告知它有一个 10,000 字节的窗口，于是发送了 20 个每个 500 字节的报文段。第一个报文段丢失了，其余 19 个都被收到了。但由于第一个报文段从未到达，其余 19 个报文段一个也无法得到确认！

> **KEY CONCEPT** TCP’s acknowledgment system is cumulative. This means that if a segment is lost in transit, no subsequent segments can be acknowledged until the missing one is retransmitted and successfully received.
>
> **核心概念**：TCP 的确认系统是累计的。这意味着如果一个报文段在传输中丢失，在缺失的报文段被重传并成功接收之前，任何后续报文段都无法得到确认。

### Policies for Dealing with Outstanding Unacknowledged Segments / 处理未决未确认报文段的策略

How do we handle retransmissions when there are subsequent segments outstanding beyond the lost segment? In our example, when the server experiences a retransmission timeout on Segment 3, it must decide what to do about Segment 4, when it simply doesn’t know whether or not the client received it. In our worst-case scenario, we have 19 segments that may or may not have shown up at the client after the first one that was lost.

当丢失报文段之后还有其他未决的后续报文段时，我们该如何处理重传？在我们的示例中，当服务器在报文段 3 上遇到重传超时时，它必须决定如何处理报文段 4，而此时它根本不知道客户端是否收到了报文段 4。在最坏的情况下，第一个丢失报文段之后的 19 个报文段可能到达了客户端，也可能没有。

We have two possible ways to handle this situation:

我们有两种可能的方法来处理这种情况：

- **Retransmit Only Timed-Out Segments** This is the more conservative, or if you prefer, optimistic approach. We retransmit only the segment that timed out, hoping that the other segments beyond it were successfully received. This method is best if the segments after the timed-out segment actually showed up. It doesn’t work so well if they did not. In the latter case, each segment would need to time out individually and be retransmitted. Imagine that in our worst-case scenario, all twenty 500-byte segments were lost. We would need to wait for Segment 1 to time out and be retransmitted. This retransmission would be acknowledged (we hope), but then we would get stuck waiting for Segment 2 to time out and be resent. We would need to do this many times.

- **仅重传超时报文段**：这是较为保守（或者按你的说法，较为乐观）的方法。我们只重传超时的那个报文段，希望它之后的其他报文段已成功收到。如果超时报文段之后的报文段确实到达了，这种方法效果最好；但如果它们没有到达，效果就不太理想。在后一种情况下，每个报文段都需要单独超时并重传。试想在最坏的情况下，所有 20 个 500 字节的报文段都丢失了：我们得等待报文段 1 超时并重传；这次重传（希望）得到确认后，我们又会卡住等待报文段 2 超时并重发。我们需要这样反复很多次。

- **Retransmit All Outstanding Segments** This is the more aggressive, or pessimistic, method. Whenever a segment times out, we resend not only that segment, but all other segments that are still unacknowledged. This method ensures that any time there is a holdup with acknowledgments, we refresh all outstanding segments to give the other device an extra chance at receiving them, in case they, too, were lost. In the case where all 20 segments were lost, this saves substantial amounts of time over the alternative, optimistic approach. The problem here is that these retransmissions may not be necessary. If the first of 20 segments was lost and the other 19 were actually received, we would be resending 9500 bytes of data (plus headers) for no reason.

- **重传所有未决报文段**：这是较为激进（或悲观）的方法。每当某个报文段超时，我们不仅重发该报文段，还重发所有仍未确认的其他报文段。这种方法确保只要确认受阻，我们就刷新所有未决报文段，以防它们也丢失了，从而给对方额外的接收机会。在所有 20 个报文段都丢失的情况下，这比另一种乐观方法节省了大量时间。问题在于这些重传可能是不必要的。如果 20 个报文段中的第 1 个丢失了，而其余 19 个实际上已收到，那么我们就会白白重发 9,500 字节的数据（外加首部）。

Since TCP doesn’t know whether these other segments showed up, it cannot know which method is better. It must simply make an executive decision to use one approach or the other and hope for the best. In the example shown in Figure 49-1, I demonstrated the conservative, optimistic approach: Only the lost segment of the file was retransmitted. Figure 49-2 illustrates the alternative aggressive, pessimistic approach to retransmission.

由于 TCP 不知道这些其他报文段是否已经到达，它无法判断哪种方法更好。它只能做出决定采用其中一种方法，并寄希望于最好的结果。在图 49-1 所示的示例中，我演示了保守、乐观的方法：只重传了文件中丢失的那个报文段。图 49-2 展示了另一种激进、悲观的重传方法。

![Figure 49-2: TCP aggressive retransmission example / 图 49-2：TCP 激进重传示例](images/fig_49_2.png)

> **Figure 49-2:** This example is the same as that shown in Figure 49-1, except that here the server is taking an “aggressive” approach to retransmitting lost segments. When Segment 3 times out, both Segments 3 and 4 are retransmitted, and their retransmission timers restarted. (In this case, Segment 4 already arrived, so this extra transmission was not useful.)
>
> **图 49-2**：该示例与图 49-1 相同，不同之处在于服务器在这里采用了“激进”的方法来重传丢失报文段。当报文段 3 超时时，报文段 3 和报文段 4 都被重传，且它们的重传定时器被重新启动。（在此情形下，报文段 4 已经到达，因此这次额外的传输并没有用。）

> **KEY CONCEPT** There are two approaches to handling retransmission in TCP. In the more conservative approach, only the segments whose timers expire are retransmitted. This saves bandwidth, but it may cause performance degradation if many segments in a row are lost. The alternative is that when a segment’s retransmission timer expires, both it and all subsequent unacknowledged segments are retransmitted. This provides better performance if many segments are lost, but it may waste bandwidth on unnecessary retransmissions.
>
> **核心概念**：TCP 处理重传有两种方法。在较为保守的方法中，只重传定时器到期的报文段。这可以节省带宽，但如果连续丢失多个报文段，可能会导致性能下降。另一种方法是，当某个报文段的重传定时器到期时，同时重传它以及所有后续未确认的报文段。如果丢失了多个报文段，这能提供更好的性能，但可能会在不必要的重传上浪费带宽。

This lack of knowledge about noncontiguous segments is the core of the problem. The solution is to extend the basic TCP sliding window algorithm with an optional feature that allows a device to acknowledge noncontiguous segments individually. This feature, introduced in RFC 1072 and refined in RFC 2018, is called TCP selective acknowledgment, abbreviated SACK.

对非连续报文段缺乏了解正是问题的核心。解决方案是通过一项可选特性来扩展基本的 TCP 滑动窗口算法，使设备能够单独确认非连续的报文段。这项在 RFC 1072 中引入并在 RFC 2018 中完善的特性称为 TCP 选择性确认（selective acknowledgment），缩写为 SACK。

### A Better Solution: Selective Acknowledgment (SACK) / 更好的解决方案：选择性确认（SACK）

To use SACK, the two devices on the connection must both support the feature, and must enable it by negotiating the Selective Acknowledge Permitted (SACK-Permitted) option in the SYN segment they use to establish the connection. Assuming this is done, either device is then permitted to include in a regular TCP segment a Selective Acknowledgment (SACK) option. This option contains a list of sequence number ranges of segments of data that have been received but have not been acknowledged, since they are noncontiguous.

要使用 SACK，连接上的两台设备都必须支持该特性，并且必须在建立连接所用的 SYN 报文段中通过协商“允许选择性确认（SACK-Permitted）”选项来启用它。完成协商后，任何一方都可以在常规 TCP 报文段中包含“选择性确认（SACK）”选项。该选项包含一个序列号范围列表，列出那些已经收到但由于不连续而尚未确认的数据报文段。

Each device modifies its retransmission queue so that each segment includes a flag that is set to 1 if the segment has been selectively acknowledged—the SACK bit. The device then uses a modified version of the aggressive method illustrated in Figure 49-2, where upon retransmission of a segment, all later segments are also retransmitted unless their SACK bits are set to 1.

每台设备都会修改其重传队列，使每个报文段都包含一个标志位：如果该报文段已被选择性确认，该标志位就设为 1——即 SACK 位。然后，设备使用图 49-2 所示激进方法的改进版本：当重传某个报文段时，所有后续报文段也会被重传，除非它们的 SACK 位被设为 1。

> **KEY CONCEPT** The optional TCP selective acknowledgment feature provides a more elegant way of handling subsequent segments when a retransmission timer expires. When a device receives a noncontiguous segment, it includes a special Selective Acknowledgment (SACK) option in its regular acknowledgment that identifies noncontiguous segments that have already been received, even if they are not yet acknowledged. This saves the original sender from needing to retransmit them.
>
> **核心概念**：可选的 TCP 选择性确认特性为在重传定时器到期时处理后续报文段提供了一种更优雅的方式。当设备收到非连续报文段时，它会在常规确认中包含一个特殊的 SACK 选项，标识已经收到但尚未正式确认的非连续报文段。这使原始发送方无需重传它们。

For example, in our four-segment case, if the client receives Segment 4 but not Segment 3, when it sends back a segment with an Acknowledgment Number field value of 201 (for Segments 1 and 2), it can include a SACK option that specifies, “I have received bytes 361 through 500, but they are not yet acknowledged.” This can also be done in a second acknowledgment segment if Segment 4 arrives well after Segments 1 and 2. The server recognizes this as the range of bytes for Segment 4, and turns on the SACK bit for Segment 4. When Segment 3 is retransmitted, the server sees that the SACK bit for Segment 4 is on and does not retransmit it. This is illustrated in Figure 49-3.

例如，在我们的四个报文段案例中，如果客户端收到了报文段 4 而没有收到报文段 3，那么在它发回确认号字段值为 201（针对报文段 1 和报文段 2）的报文段时，可以包含一个 SACK 选项，指明：“我已收到字节 361 到 500，但尚未确认。”如果报文段 4 在报文段 1 和报文段 2 之后很久才到达，也可以在第二条确认报文段中这样做。服务器将其识别为报文段 4 的字节范围，并打开报文段 4 的 SACK 位。当报文段 3 被重传时，服务器看到报文段 4 的 SACK 位处于开启状态，就不会重传它。这如图 49-3 所示。

After Segment 3 is retransmitted, the SACK bit for Segment 4 is cleared. This is done for robustness, to handle cases where, for whatever reason, the client changes its mind about having received Segment 4. The client should send an acknowledgment with an Acknowledgment Number of 501 or higher, officially indicating receipt of Segments 3 and 4. If this does not happen, the server must receive another selective acknowledgment for Segment 4 to turn its SACK bit back on. Otherwise, it will be automatically resent when its timer expires or when Segment 3 is retransmitted.

报文段 3 重传后，报文段 4 的 SACK 位会被清除。这样做是为了提高健壮性，以应对客户端出于某种原因撤回已收到报文段 4 的情况。客户端应发送确认号为 501 或更高的确认，正式表明已收到报文段 3 和报文段 4。如果未能如此，服务器必须再次收到针对报文段 4 的选择性确认才能重新打开其 SACK 位。否则，当报文段 4 的定时器到期或报文段 3 再次重传时，它将被自动重发。

![Figure 49-3: TCP retransmission with selective acknowledgment (SACK) / 图 49-3：使用选择性确认（SACK）的 TCP 重传](images/fig_49_3.png)

> **Figure 49-3:** This is the example from Figures 49-1 and 49-2, changed to use the optional selective acknowledge feature. After receiving Parts 1, 2, and 4 of the file, the client sends an acknowledgment for 1 and 2 that includes a SACK for Part 4. This tells the server not to resend Part 4 when Part 3’s timer expires.
>
> **图 49-3**：这是图 49-1 和图 49-2 的示例，改为使用可选的选择性确认特性。在收到文件的第 1、2 和 4 部分后，客户端发送针对 1 和 2 的确认，并附上针对第 4 部分的 SACK。这告诉服务器在第 3 部分的定时器到期时不要重发第 4 部分。

## TCP Adaptive Retransmission and Retransmission Timer Calculations / TCP 自适应重传与重传定时器计算

Whenever a TCP segment is transmitted, a copy of it is also placed on the retransmission queue. When the segment is placed on the queue, a retransmission timer is started for the segment, which starts from a particular value and counts down to zero. This timer controls how long a segment can remain unacknowledged before the sender gives up, concludes that the segment is lost, and sends it again.

每当发送一个 TCP 报文段时，其副本也会被放入重传队列。报文段放入队列的同时，会为该报文段启动一个重传定时器，它从某个特定值开始倒计时至零。该定时器控制发送方在放弃、判定报文段丢失并重新发送之前，允许该报文段保持未确认状态的时间长度。

The length of time we use for retransmission timer is thus very important. If it is set too low, we might start retransmitting a segment that was actually received, because we didn’t wait long enough for the acknowledgment of that segment to arrive. Conversely, if we set the timer too long, we waste time waiting for an acknowledgment that will never arrive, reducing overall performance.

因此，我们为重传定时器设置的时长非常重要。如果设置得太短，可能会因为等待该报文段确认到达的时间不够长，而开始重传一个实际上已经收到的报文段。反之，如果设置得太长，就会浪费时间等待一个永远不会到达的确认，从而降低整体性能。

Ideally, we would like to set the retransmission timer to a value just slightly larger than the round-trip time (RTT) between the two TCP devices; that is, the typical time it takes to send a segment from a client to a server and the server to send an acknowledgment back to the client (or the other way around, of course). The problem is that there is no such typical RTT. There are two main reasons for this:

理想情况下，我们希望将重传定时器设置为略大于两台 TCP 设备之间的往返时间（RTT）的值；也就是说，从客户端向服务器发送报文段并由服务器向客户端发回确认（当然，反过来也一样）所需的典型时间。问题在于，并不存在这样一个固定的“典型 RTT”，主要原因有两个：

- **Differences in Connection Distance** Suppose you are at work in the United States, and during your lunch hour, you transfer a large file between your workstation and a local server connection using 100 Mbps Fast Ethernet. At the same time, you are downloading a picture of your nephew from your sister’s personal website, which is connected to the Internet using an analog modem to an ISP in a small town near Lima, Peru. Would you want both of these TCP connections to use the same retransmission timer value? I certainly hope not!

- **连接距离的差异**：假设你在美国上班，午休期间通过 100 Mbps 快速以太网在工作站和本地服务器之间传输一个大文件。与此同时，你还在从你妹妹的个人网站下载你外甥的照片，而该网站是通过模拟调制解调器连接到秘鲁利马附近一个小镇的 ISP 上网的。你会希望这两条 TCP 连接使用相同的重传定时器值吗？我当然希望不是！

- **Transient Delays and Variability** The amount of time it takes to send data between any two devices will vary over time due to various happenings on the internetwork: fluctuations in traffic, router loads, and so on. To see an example of this for yourself, try typing `ping www.tcpipguide.com` from the command line of an Internet-connected PC, and you’ll see how the reported times can vary.

- **瞬时延迟与波动性**：由于互连网络上发生的各种情况（流量波动、路由器负载等），任意两台设备之间发送数据所需的时间会随时间变化。如果想亲自看看例子，可以尝试在联网 PC 的命令行中输入 `ping www.tcpipguide.com`，你就会看到报告的时间是如何变化的。

It is for these reasons that TCP does not attempt to use a static, single number for its retransmission timers. Instead, TCP uses a dynamic, or adaptive retransmission scheme.

正是由于这些原因，TCP 不会试图为其重传定时器使用静态的单一数值。相反，TCP 采用动态的、即自适应重传（adaptive retransmission）方案。

### Adaptive Retransmission Based on RTT Calculations / 基于 RTT 计算的自适应重传

TCP attempts to determine the approximate RTT between the devices and adjusts it over time to compensate for increases or decreases in the average delay. The practical issues of how this is done are important, but they are not covered in much detail in the main TCP standard. However, RFC 2988, “Computing TCP’s Retransmission Timer,” discusses the issue extensively.

TCP 试图确定设备之间的大致 RTT，并随时间进行调整，以补偿平均延迟的增加或减少。具体如何实现这一点的实际问题非常重要，但主要 TCP 标准对此并未详述。不过，RFC 2988《Computing TCP’s Retransmission Timer》对此进行了广泛讨论。

RTTs can bounce up and down, so we want to aim for an average RTT value for the connection. This average should respond to consistent movement up or down in the RTT, without overreacting to a few very slow or very fast acknowledgments. To allow this to happen, the RTT calculation uses a smoothing formula:

RTT 可能会上下波动，因此我们希望得出该连接的平均 RTT 值。这个平均值应该对 RTT 持续的上升或下降作出响应，同时不对少数非常慢或非常快的确认过度反应。为此，RTT 计算使用了以下平滑公式：

`New RTT = (α × Old RTT) + ((1 − α) × Newest RTT Measurement)`

`新 RTT = (α × 旧 RTT) + ((1 − α) × 最新 RTT 测量值)`

where α (alpha) is a smoothing factor between 0 and 1. Higher values of α (closer to 1) provide better smoothing and avoid sudden changes as a result of one very fast or very slow RTT measurement. Conversely, this also slows down how quickly TCP reacts to more sustained changes in RTT. Lower values of alpha (closer to 0) make the RTT change more quickly in reaction to changes in measured RTT, but can cause overreaction when RTTs fluctuate wildly.

其中 α（alpha）是介于 0 和 1 之间的平滑因子。较高的 α 值（更接近 1）能提供更好的平滑效果，避免因某次极快或极慢的 RTT 测量值而产生突变；但反过来，这也会减慢 TCP 对更持续的 RTT 变化作出反应的速度。较低的 α 值（更接近 0）会使 RTT 更快地随测量值变化，但在 RTT 剧烈波动时可能导致过度反应。

### Acknowledgment Ambiguity / 确认二义性

Measuring the RTT between two devices is simple in concept: Note the time that a segment is sent, note the time that an acknowledgment is received, and subtract the two. The measurement is more tricky in actual implementation, however.

测量两台设备之间的 RTT 在概念上很简单：记下报文段发送的时间，记下收到确认的时间，然后两者相减。然而，在实际实现中，测量要棘手得多。

One of the main potential “gotchas” occurs when a segment is assumed lost and is retransmitted. The retransmitted segment carries nothing that distinguishes it from the original. When an acknowledgment is received for this segment, it’s unclear whether this corresponds to the retransmission or the original segment. Even though we decided the segment was lost and retransmitted it, it’s possible the segment eventually got there, after taking a long time, or that the segment got there quickly but the acknowledgment took a long time!

主要潜在陷阱之一发生在某个报文段被认为丢失并被重传时。重传的报文段不包含任何将其与原始报文段区分开来的信息。当收到该报文段的确认时，不清楚它是对应于重传报文段还是原始报文段。尽管我们判定该报文段已丢失并重传了它，但也有可能原始报文段在经历了很长时间后最终还是到达了，或者报文段很快就到达了，只是确认花了很长时间！

This is called acknowledgment ambiguity, and it is not trivial to resolve. We can’t just decide to assume that an acknowledgment always goes with the oldest copy of the segment sent, because this makes the RTT appear too high. We also don’t want to just assume an acknowledgment always goes with the latest sending of the segment, as that may artificially lower the average RTT.

这被称为确认二义性（acknowledgment ambiguity），解决它并非易事。我们不能简单地假设确认总是对应于最早发送的那个报文段副本，因为这会使 RTT 显得过高；我们也不希望简单地假设确认总是对应于最新发送的报文段，因为这可能会人为拉低平均 RTT。

### Refinements to RTT Calculation and Karn’s Algorithm / RTT 计算的改进与 Karn 算法

TCP’s solution is based on the use of a technique called Karn’s algorithm, after its inventor, Phil Karn. The main change this algorithm makes is the separation of the calculation of average RTT from the calculation of the value to use for timers on retransmitted segments.

TCP 的解决方案基于一种称为 Karn 算法的技术，以其发明者 Phil Karn 的名字命名。该算法所做的主要改变，是将平均 RTT 的计算与重传报文段定时器所使用数值的计算分离开来。

The first change made under Karn’s algorithm is to not use measured RTT for any segments that are retransmitted in the calculation of the overall average RTT for the connection. This completely eliminates the problem of acknowledgment ambiguity.

Karn 算法所做的第一项改变是：在计算连接的总体平均 RTT 时，不使用任何重传报文段的测量 RTT。这彻底消除了确认二义性问题。

However, this by itself, would not allow increased delays due to retransmissions to affect the average RTT. For this, we need the second change: incorporation of a timer backoff scheme for retransmitted segments. We start by setting the retransmission timer for each newly transmitted segment based on the current average RTT. When a segment is retransmitted, the timer is not reset to the same value it was set for the initial transmission. It is “backed off,” or increased, using a multiplier (typically 2) to give the retransmission more time to be received. The timer continues to be increased until a retransmission is successful, up to a certain maximum value. This prevents retransmissions from being sent too quickly and further adding to network congestion.

然而，单靠这一点无法让因重传导致的延迟增加反映到平均 RTT 中。为此，我们需要第二项改变：为重传报文段引入定时器退避（backoff）方案。我们首先根据当前的平均 RTT 为每个新发送的报文段设置重传定时器。当某个报文段被重传时，定时器不会重置为初次发送时的相同值，而是使用一个乘数（通常为 2）将其“退避”即增大，以便给重传留出更多接收时间。定时器会持续增大，直到重传成功，但不会超过某个最大值。这可以防止过快发送重传并进一步加剧网络拥塞。

Once the retransmission succeeds, the RTT is kept at the longer (backed-off) value until a valid RTT can be measured on a segment that is sent and acknowledged without retransmission. This permits a device to respond with longer timers to occasional circumstances that cause delays to persist for a period of time on a connection, while eventually having the RTT settle back to a long-term average when normal conditions resume.

一旦重传成功，RTT 会保持在较长的（退避后的）值，直到在某个未经重传即成功发送并得到确认的报文段上测得有效的 RTT。这使得设备能够在连接上偶尔出现持续一段时间的延迟时使用更长的定时器进行应对，同时在正常情况恢复后最终让 RTT 回落到长期平均值。

> **KEY CONCEPT** TCP uses an adaptive retransmission scheme that automatically adjusts the amount of time to which retransmission timers are set, based on the average amount of time it takes to send segments between devices. This helps avoid retransmitting potentially lost segments too quickly or too slowly.
>
> **核心概念**：TCP 使用自适应重传方案，根据设备之间发送报文段所需的平均时间自动调整重传定时器的设置时长。这有助于避免过快或过慢地重传可能丢失的报文段。

## TCP Window Size Adjustment and Flow Control / TCP 窗口大小调整与流量控制

We have seen the importance of the concept of window size to TCP’s sliding window mechanism. In a connection between a client and a server, the client tells the server the number of bytes it is willing to receive at one time from the server; this is the client’s receive window, which becomes the server’s send window. Likewise, the server tells the client how many bytes of data it is willing to take from the client at one time; this is the server’s receive window and the client’s send window.

我们已经看到了窗口大小这一概念对 TCP 滑动窗口机制的重要性。在客户端和服务器之间的连接中，客户端告诉服务器它一次愿意从服务器接收多少字节；这是客户端的接收窗口，也就是服务器的发送窗口。同样，服务器告诉客户端它一次愿意从客户端接收多少字节的数据；这是服务器的接收窗口，也是客户端的发送窗口。

The use of these windows is demonstrated in Chapter 48, where we discussed TCP’s basic data transfer and acknowledgment mechanism. However, just as the example in that chapter was simplified because I didn’t show what happens with lost segments, there’s another way that it doesn’t reflect the real-world conditions of an actual Internet: the send and receive window sizes never changed during the course of communication.

第 48 章讨论 TCP 的基本数据传输和确认机制时演示了这些窗口的用法。不过，正如那一章的示例因为没有展示丢失报文段的情况而被简化一样，它还有另一个方面没有反映真实互联网环境的情况：在通信过程中，发送窗口和接收窗口的大小从未发生改变。

To understand why the window size may fluctuate, we need to understand what it represents. The simplest way of considering the window size is that it indicates the size of the device’s receive buffer for the particular connection. That is, window size represents how much data a device can handle from its peer at one time before it is passed to the application process. Let’s consider the example in Chapter 48. I said that the server’s window size was 360. This means the server is willing to take no more than 360 bytes at a time from the client.

要理解窗口大小为何会波动，我们需要了解它代表什么。理解窗口大小最简单的方式是，它指示了设备为该特定连接分配的接收缓冲区的大小。也就是说，窗口大小表示设备在将数据传递给应用进程之前，一次能够处理多少来自对端的数据。让我们看第 48 章的示例。我说过服务器的窗口大小是 360。这意味着服务器一次最多只愿意从客户端接收 360 字节。

When the server receives data from the client, it places it into this buffer. The server must then do two distinct things with this data:

当服务器从客户端收到数据时，会将其放入这个缓冲区。随后服务器必须对这些数据做两件不同的事情：

- **Acknowledgment** The server must send an acknowledgment back to the client to indicate that the data was received.

- **确认**：服务器必须向客户端发回确认，表明数据已收到。

- **Transfer** The server must process the data, transferring it to the destination application process.

- **交付**：服务器必须处理这些数据，将其传递给目标应用进程。

It is critically important that we differentiate between these two activities. Unfortunately, the TCP standards don’t do a great job in this regard, which makes them very difficult to understand. The key point is that in the basic sliding window system, data is acknowledged when received, but not necessarily immediately transferred out of the buffer. This means that it is possible for the buffer to fill up with received data faster than the receiving TCP can empty it. When this occurs, the receiving device may need to adjust the window size to prevent the buffer from being overloaded.

区分这两项活动至关重要。遗憾的是，TCP 标准在这方面做得并不好，导致它们非常难以理解。关键在于，在基本的滑动窗口系统中，数据在收到时就会得到确认，但并不一定会立即从缓冲区中移出。这意味着接收缓冲区被已接收数据填满的速度可能会快于接收方 TCP 清空它的速度。发生这种情况时，接收设备可能需要调整窗口大小以防止缓冲区过载。

Since the window size can be used in this manner to manage the rate at which data flows between the devices at the ends of the connection, it is the method by which TCP implements flow control, one of the classic jobs of the transport layer. Flow control is vitally important to TCP, as it is the method by which devices communicate their status to each other. By reducing or increasing window size, the server and client each ensure that the other device sends data just as fast as the recipient can deal with it.

由于窗口大小可以以这种方式用于管理连接两端设备之间的数据流动速率，因此它就是 TCP 实现流量控制（flow control，传输层的经典职责之一）的方法。流量控制对 TCP 至关重要，因为它是设备之间相互传达自身状态的方法。通过减小或增大窗口大小，服务器和客户端各自确保对方发送数据的速度恰好与接收方的处理能力相匹配。

### Reducing Send Window Size to Reduce the Rate Data Is Sent / 减小发送窗口大小以降低数据发送速率

To understand window size adjustment, let’s go back to our earlier example in Chapter 48, but with a few changes. First, to keep things simple, let’s just look at the transmissions made from the client to the server, not the server’s replies (other than acknowledgments)—this is illustrated in Figure 48-7. As before, the client sends 140 bytes to the server. After sending the 140 bytes, the client has 220 bytes remaining in its usable window: 360 bytes in the send window less the 140 bytes it just sent.

为了理解窗口大小的调整，让我们回到第 48 章中前面的示例，并做一些改动。首先，为简单起见，我们只看从客户端到服务器的传输，不看服务器的回复（确认除外）——这如图 48-7 所示。和以前一样，客户端向服务器发送 140 字节。发送这 140 字节后，客户端的可用窗口中还剩 220 字节：发送窗口的 360 字节减去刚刚发送的 140 字节。

Sometime later, the server receives the 140 bytes and puts them in the buffer. Now, in an ideal world, the 140 bytes go into the buffer, and they are acknowledged and immediately removed from the buffer. Another way of thinking of this is that the buffer is of infinite size and can hold as much as the client can send. The buffer’s free space remains 360 bytes in size, so the same window size can be advertised back to the client. This was the simplification in the previous example.

过了一会儿，服务器收到这 140 字节并将它们放入缓冲区。在理想世界中，这 140 字节进入缓冲区后，被确认并立即从缓冲区中移除。另一种理解方式是缓冲区大小是无限的，客户端发多少它都能装下。缓冲区的可用空间仍保持为 360 字节，因此可以向客户端通告相同的窗口大小。这就是前面示例所做的简化。

As long as the server can process the data as fast as it comes in, it will keep the window size at 360 bytes. The client, upon receipt of the acknowledgment of 140 bytes and the same window size it had before, slides the full 360-byte window 140 bytes to the right. Since there are now 0 unacknowledged bytes, the client can now once again send 360 bytes of data. These correspond to the 220 bytes that were formerly in the usable window, plus 140 new bytes for the ones that were just acknowledged.

只要服务器处理数据的速度跟得上接收速度，它就会将窗口大小保持在 360 字节。客户端收到这 140 字节的确认以及与之前相同的窗口大小后，会将完整的 360 字节窗口向右滑动 140 字节。由于现在未确认的字节数为 0，客户端又可以再次发送 360 字节的数据。这对应于先前可用窗口中的 220 字节，加上刚刚得到确认的 140 个新字节。

In the real world, however, that server might be dealing with dozens, hundreds, or even thousands of TCP connections. TCP might not be able to process the data immediately. Alternatively, it is possible the application itself might not be ready for the 140 bytes for whatever reason. In either case, the server’s TCP may not be able to immediately remove all 140 bytes from the buffer. If so, upon sending an acknowledgment back to the client, the server will want to change the window size that it advertises to the client, to reflect the fact that the buffer is partially filled.

然而，在现实世界中，该服务器可能同时在处理几十、几百甚至几千条 TCP 连接。TCP 可能无法立即处理这些数据。或者，应用程序本身也可能出于某种原因尚未准备好接收这 140 字节。无论哪种情况，服务器的 TCP 都可能无法立即从缓冲区中移除全部 140 字节。如果是这样，在向客户端发回确认时，服务器就会希望更改它向客户端通告的窗口大小，以反映缓冲区已部分被占用的事实。

Suppose that we receive 140 bytes, but are able to send only 40 bytes to the application, leaving 100 bytes in the buffer. When we send back the acknowledgment for the 140 bytes, the server can reduce its send window by 100 bytes, to 260 bytes. When the client receives this segment from the server, it will see the acknowledgment of the 140 bytes sent and slide its window 140 bytes to the right. However, as it slides this window, it reduces its size to only 260 bytes. We can consider this as

假设我们收到了 140 字节，但只能向应用程序交付 40 字节，缓冲区中还剩 100 字节。在发回这 140 字节的确认时，服务器可以将通告的发送窗口减少 100 字节，至 260 字节。当客户端收到服务器的这个报文段时，它会看到已发送的 140 字节得到了确认，并将窗口向右滑动 140 字节。但是，在滑动窗口的同时，它会将窗口大小缩小到只有 260 字节。我们可以将此视为

sliding the left edge of the window 140 bytes, but the right edge only 40 bytes. The new, smaller window ensures that the server receives a maximum of 260 bytes from the client, which will fit in the 260 bytes remaining in its receive buffer. This is illustrated in the first exchange of messages (steps 1 through 3) at the top of Figure 49-4.

将窗口的左边缘向右滑动 140 字节，但右边缘仅滑动 40 字节。这个新的、更小的窗口确保服务器最多只会从客户端接收 260 字节，恰好能放入其接收缓冲区剩余的 260 字节空间中。这在图 49-4 顶部的第一次报文交换（步骤 1 至步骤 3）中进行了演示。

![Figure 49-4: TCP window size adjustments and flow control This diagram shows three message cycles, each of which results in the server reducing its receive window. In the first cycle, the server reduces it from 360 to 260 bytes, so the client’s usable window can increase by only 40 bytes when it gets the server’s acknowledgment. In the second and third cycles, the server reduces the window size by the amount of data it receives, which temporarily freezes the client’s send window size, halting it from sending new data. / 图 49-4：TCP 窗口大小调整与流量控制 该图展示了三个报文周期，每个周期都会导致服务器减小其接收窗口。在第一个周期中，服务器将窗口从 360 字节减小到 260 字节，因此客户端收到服务器确认后，其可用窗口仅能增加 40 字节。在第二个和第三个周期中，服务器按其收到的数据量等额减小窗口大小，这暂时冻结了客户端的发送窗口大小，阻止其发送新数据。](images/fig_49_4.png)

### Reducing Send Window Size to Stop the Sending of New Data / 减小发送窗口大小以停止发送新数据

What if the server is so bogged down that it cannot process any of the bytes received? Let’s suppose that the next transmission from the client is 180 bytes in size, but the server is so busy it cannot remove any of them.

如果服务器忙得不可开交，根本无法处理任何接收到的字节，情况会怎样呢？假设客户端的下一次传输大小为 180 字节，但服务器非常繁忙，无法从中移出任何字节。

In this case, the server could buffer the 180 bytes and, in the acknowledgment it sends for those bytes, reduce the window size by the same amount: from 260 to 80 bytes. When the client received the acknowledgment for 180 bytes, it would see the window size had reduced by 180 bytes as well. It would slide its window by the same amount as the window size was reduced! This is effectively like the server saying, “I acknowledge receipt of 180 bytes, but I am not allowing you to send any new bytes to replace them.” Another way of looking at this is that the left edge of the window slides 180 bytes, while the right edge remains fixed. And as long as the right edge of the window doesn’t move, the client cannot send any more data than it could before receipt of the acknowledgment. This is the middle exchange (steps 4 to 6) in Figure 49-4.

在这种情况下，服务器可以将这 180 字节缓冲下来，并在针对这些字节发回的确认中，将窗口大小等额减小：从 260 字节减至 80 字节。当客户端收到这 180 字节的确认时，它会看到窗口大小也减小了 180 字节。它会将窗口向右滑动与窗口缩小量相同的距离！这实际上相当于服务器在说：“我确认收到了 180 字节，但我不允许你发送任何新字节来填补它们。”另一种理解方式是：窗口的左边缘滑动了 180 字节，而右边缘保持不变。只要窗口的右边缘不移动，客户端就不能比收到确认之前发送更多的数据。这就是图 49-4 中间的那次交换（步骤 4 至步骤 6）。

### Closing the Send Window / 关闭发送窗口

This process of window adjustment can continue, and, of course, can be done by both devices, even though we are considering only the client-sends-to-server side of the equation here. If the server continues to receive data from the client faster than it can pump it out to the application, it will continue to reduce the size of its receive window.

这种窗口调整过程可以继续进行，当然，双方设备都可以执行此操作，尽管我们在这里只考虑“客户端向服务器发送”这一侧的情况。如果服务器从客户端接收数据的速度持续快于它将数据传递给应用程序的速度，它就会继续减小其接收窗口的大小。

To continue our example, suppose that after the send window is reduced to 80 bytes, the client sends a third request, this one 80 bytes in length, but the server is still busy. The server then reduces its window all the way down to 0, which is called closing the window. This tells the client the server is very overloaded, and it should stop routine sending of data entirely, as shown in the bottom third of Figure 49-4. Later on, when the server is less loaded down, it can increase the window size for this connection again, permitting more data to be transferred.

继续我们的示例：假设在发送窗口减小到 80 字节后，客户端发送了第三个请求，长度为 80 字节，但服务器仍然繁忙。于是服务器将其窗口一直减小到 0，这称为**关闭窗口（closing the window）**。这告诉客户端服务器已严重过载，应当完全停止常规的数据发送，如图 49-4 底部三分之一处所示。稍后，当服务器负载减轻时，它可以再次增大该连接的窗口大小，从而允许传输更多数据。

> **KEY CONCEPT / 核心概念**
>
> The TCP sliding window system is used not just for ensuring reliability through acknowledgments and retransmissions, but it is also the basis for TCP’s flow control mechanism. By increasing or reducing the size of its receive window, a device can raise or lower the rate at which its connection partner sends it data. In the case where a device becomes extremely busy, it can even reduce the receive window to zero. This will close the window and halt any further transmissions of data until the window is reopened.
>
> TCP 滑动窗口系统不仅用于通过确认和重传来确保可靠性，它也是 TCP 流量控制机制的基础。通过增大或减小接收窗口的大小，设备可以提高或降低连接对端向其发送数据的速率。当设备变得极其繁忙时，它甚至可以将接收窗口减小到零。这将关闭窗口，并暂停任何进一步的数据传输，直到窗口重新打开。

While conceptually simple, flow control using window size adjustment can be very tricky. If we aren’t careful about how we make changes to window size, we can introduce serious problems in the operation of TCP. There are also special situations that can occur, especially in cases where the window size is made small in response to a device becoming busy. The next two sections explore window management issues and changes that need to be made to the basic sliding window system to address them.

虽然在概念上很简单，但利用窗口大小调整来实现流量控制可能会非常棘手。如果我们在更改窗口大小时不加小心，就可能会给 TCP 的运行引入严重问题。此外还可能出现一些特殊情况，尤其是当设备因繁忙而将窗口调小时。接下来的两节将探讨窗口管理问题，以及为解决这些问题而需要对基本滑动窗口系统所做的修改。

## TCP Window Management Issues / TCP 窗口管理问题

Each of the two devices on a TCP connection can adjust the window size it advertises to the other, to control the flow of data over the connection. Reducing the size of the window forces the other device to send less data; increasing the window size lets more data flow. In theory, we should be able to just let the TCP software on each of the devices change the window size as needed to match the speed at which data both enters the buffer and is removed from it to be sent to the receiving application.

TCP 连接上的两台设备都可以各自调整向对方通告的窗口大小，以控制连接上的数据流。减小窗口大小会迫使另一台设备发送更少的数据；增大窗口大小则允许更多的数据流动。从理论上讲，我们应该只需让每台设备上的 TCP 软件根据需要更改窗口大小，使其与数据进入缓冲区以及从缓冲区移出并发送给接收应用程序的速度相匹配即可。

Unfortunately, certain changes in window size can lead to undesirable consequences. These can occur both when the size of the window is reduced and when it is increased. For this reason, there are a few issues related to window size management that we need to consider. As in previous sections, we’ll use for illustration a modification of the same client/server example introduced in Chapter 48.

不幸的是，某些窗口大小的变化可能会导致不良后果。无论是在窗口减小时还是增大时，都可能发生这种情况。因此，我们需要考虑几个与窗口大小管理相关的问题。与前面的小节一样，我们将对第 48 章中引入的同一客户端/服务器示例稍作修改来进行说明。

### Problems Associated with Shrinking the TCP Window / 收缩 TCP 窗口相关的问题

One window size management matter is related to just how quickly a device reduces the size of its receive window when it gets busy. Let’s say the server starts with a 360-byte receive window, as in the aforementioned example, and receives 140 bytes of data that it acknowledges but cannot remove from the buffer immediately. The server can respond by reducing the size of the window it advertises back to the client. In the case where no bytes can be removed from the buffer at all, the window size is reduced by the same 140 bytes that were added to the buffer. This freezes the right edge of the client’s send window, so it cannot send any additional data when it gets an acknowledgment.

窗口大小管理中的一个问题涉及设备在变忙时减小其接收窗口的速度有多快。假设服务器像上述示例那样以 360 字节的接收窗口开始，收到了 140 字节的数据并予以确认，但无法立即将其从缓冲区移出。服务器可以通过减小通告给客户端的窗口大小来进行响应。在完全无法从缓冲区移出任何字节的情况下，窗口大小会按添加到缓冲区的相同字节数（140 字节）减小。这会冻结客户端发送窗口的右边缘，使其在收到确认时无法发送任何额外的数据。

What if the server were so overloaded that we actually needed to reduce the size of the buffer itself? Say memory was short and the operating system said, “I know you have 360 bytes allocated for the receive buffer for this connection, but I need to free up memory, so now you only have 240.” The server still cannot immediately process the 140 bytes it received, so it would need to drop the window size it sent back to the client all the way from 360 bytes down to 100 bytes (240 in the total buffer less the 140 already received).

如果服务器过载严重，以至于实际上需要减小缓冲区本身的大小呢？假设内存紧张，操作系统说：“我知道你为这个连接分配了 360 字节的接收缓冲区，但我需要释放内存，所以现在你只有 240 字节了。”服务器仍然无法立即处理收到的 140 字节，因此它需要把发回给客户端的窗口大小从 360 字节一路降到 100 字节（总缓冲区 240 字节减去已接收的 140 字节）。

In effect, doing this actually moves the right edge of the client’s send window back to the left. It says, “Not only can’t you send more data when you receive this acknowledgment, but you now can send less when you do send data.” In TCP parlance, this is called shrinking the window.

实际上，这样做会把客户端发送窗口的右边缘向左回退。它相当于在说：“你收到这个确认后不仅不能发送更多数据，而且现在发送数据时允许发的数据还变少了。”在 TCP 术语中，这称为**收缩窗口（shrinking the window）**。

There’s a very serious problem with doing this, however: While the original 140 bytes were in transit from the client to the server, the client still thought it had 360 bytes of total window, of which 220 bytes were usable (360 less 140). The client may well have already sent some of those 220 bytes of data to the server before it got the notification that the server had shrunk the window! If so, and the server reduced its buffer to 240 bytes with 140 used, when those 220 bytes showed up at the server, only 100 would fit, and any additional ones would need to be discarded. This would force the client to need to retransmit that data, which is inefficient. Figure 49-5 illustrates graphically how this situation would play out.

然而，这样做存在一个非常严重的问题：当最初的 140 字节还在从客户端传往服务器的途中时，客户端仍以为自己拥有 360 字节的总窗口，其中 220 字节是可用的（360 减去 140）。在收到服务器收缩窗口的通知之前，客户端很可能已经向服务器发送了这 220 字节数据中的一部分！如果真是如此，而服务器已将缓冲区减至 240 字节且占用了 140 字节，那么当这 220 字节到达服务器时，只能容下 100 字节，其余多出的字节就必须被丢弃。这会迫使客户端重传那些数据，非常低效。图 49-5 以图形方式展示了这一情况会如何发展。

![Figure 49-5: The problem with shrinking the TCP window In this modification of the example of Figure 49-4, the client begins with a usable window size of 360 bytes. It sends a 140-byte segment and then a short time thereafter sends one of 180 bytes. The server is busy, however, and when it receives the first transmission, it decides to reduce its buffer to 240 bytes. It holds the 140 bytes just received and reduces its receive window all the way down to 100 bytes. When the client’s 180-byte segment arrives, there is room for only 100 of the 180 bytes in the server’s buffer. When the client gets the new window size advertisement of 100, it will have a problem, because it already has 180 bytes sent but not acknowledged. / 图 49-5：收缩 TCP 窗口引发的问题 在对图 49-4 示例的这一修改版中，客户端以 360 字节的可用窗口大小开始。它发送了一个 140 字节的报文段，不久后又发送了一个 180 字节的报文段。然而，服务器正忙，当它收到第一次传输时，决定将其缓冲区减小到 240 字节。它保留了刚收到的 140 字节，并将接收窗口一路减小到 100 字节。当客户端的 180 字节报文段到达时，服务器缓冲区中只有足够容纳其中 100 字节的空间。当客户端收到值为 100 的新窗口大小通告时，就会遇到麻烦，因为它已经有 180 字节处于已发送但未确认的状态。](images/fig_49_5.png)

### Reducing Buffer Size Without Shrinking the Window / 在不收缩窗口的情况下减小缓冲区大小

To prevent the problems associated with shrinking windows from occurring, TCP adds a simple rule to the basic sliding window mechanism: A device is not allowed to shrink the window.

为防止出现与收缩窗口相关的问题，TCP 在基本滑动窗口机制中添加了一条简单的规则：**不允许设备收缩窗口**。

Note that there is a potential terminology ambiguity here. The words shrinking and reducing are sometimes used synonymously in colloquial discussions. As we’ve seen, there’s nothing wrong with reducing the size of the window. The problem of shrinking the window refers only to the case where we reduce the window size so much that we contradict a prior window advertisement by taking back permission to send a certain number of bytes.

请注意，这里存在潜在的术语歧义。在日常讨论中，“shrinking（收缩）”和“reducing（减小）”这两个词有时会被当成同义词使用。正如我们所看到的，减小窗口大小本身没有任何问题。“收缩窗口”的问题仅指我们将窗口大小减小得过于剧烈，以至于收回了先前窗口通告中已经授予的发送一定数量字节的许可，与先前的通告自相矛盾。

Another way of looking at this is that shrinking occurs whenever the server sends back a window size advertisement smaller than what the client considers its usable window size to be at that time. In this case, the server shrunk the window, because at the time it was acknowledging the 140 bytes, it sent back a window size of 100, which is less than the 220-byte usable window the client had then.

另一种看待方式是：每当服务器发回的窗口大小通告小于客户端当时认为自己的可用窗口大小时，就会发生窗口收缩。在这个例子中，服务器收缩了窗口，因为它在确认那 140 字节的同时，发回了大小为 100 的窗口通告，而这个值小于客户端当时拥有的 220 字节可用窗口。

Of course, there may be cases where we do need to reduce a buffer, so how should this be handled? Instead of shrinking the window, the server must be more patient. In the example in the previous section, where the buffer needs to be reduced to 240 bytes, the server must send back a window size of 220, freezing the right edge of the client’s send window. The client can still fill the 360-byte buffer, but it cannot send more than that. As soon as 120 bytes are removed from the server’s receive buffer, the buffer can then be reduced in size to 240 bytes with no data loss. Then the server can resume normal operation, increasing the window size as bytes are taken from the receive buffer.

当然，有时确实需要减小缓冲区，那么应该如何处理呢？服务器不能收缩窗口，而是必须更有耐心。在上一节的示例中，当缓冲区需要减小到 240 字节时，服务器必须发回 220 字节的窗口大小，从而冻结客户端发送窗口的右边缘。客户端仍然可以填满这 360 字节的缓冲区，但不能发送超过这个数量的数据。一旦服务器接收缓冲区中移出了 120 字节，缓冲区就可以在不丢失任何数据的情况下缩小至 240 字节。之后，服务器就可以恢复正常运行，随着字节从接收缓冲区中被取出而逐渐增大窗口大小。

> **KEY CONCEPT / 核心概念**
>
> A phenomenon called shrinking the window occurs when a device reduces its receive window so much that its partner device’s usable transmit window shrinks in size (meaning that the right edge of its send window moves to the left). Since this can result in data already in transit needing to be discarded, devices must instead reduce their receive window size more gradually.
>
> 当一台设备将其接收窗口减小得过多，导致对端设备的可用发送窗口随之变小（即其发送窗口的右边缘向左移动）时，就会出现所谓“收缩窗口”的现象。由于这可能会导致已在途中的数据需要被丢弃，设备必须改为更逐步地减小其接收窗口大小。

### Handling a Closed Window and Sending Probe Segments / 处理已关闭窗口与发送探测报文段

Another special window management problem is how to deal with the case where a device must reduce the send window size all the way down to zero. As noted earlier, this is called closing the receive window. Since the server’s receive window is the client’s send window, reducing its size to zero means the client cannot send any more data. This situation continues until the client receives from the server a new acknowledgment with a nonzero Window field, which reopens the window. Then the client is able to send again.

另一个特殊的窗口管理问题是如何处理设备必须将发送窗口大小一路减小到零的情况。如前所述，这称为关闭接收窗口。由于服务器的接收窗口就是客户端的发送窗口，将其大小减至零意味着客户端不能再发送任何数据。这种状态将持续下去，直到客户端收到服务器发来的带有非零 Window（窗口）字段的新确认，从而重新打开窗口。届时客户端才能再次发送数据。

The problem with this situation is that the client must depend on receipt of the “window opening” segment from the server. Like all TCP segments, this segment is carried over IP, which is unreliable. Remember that TCP is reliable only because it acknowledges sent data and retransmits lost data if necessary, but it can never guarantee that any particular segment gets to its destination. This means that when the server tries to reopen the window with an acknowledgment segment containing a larger Window field, it’s possible that the client will never get the message. The client might conclude that a problem had occurred and terminate the connection.

这种情况的问题在于，客户端必须依赖于收到来自服务器的“打开窗口”报文段。与所有 TCP 报文段一样，该报文段也是通过不可靠的 IP 传输的。请记住，TCP 之所以可靠，仅仅是因为它会确认已发送的数据并在必要时重传丢失的数据，但它永远无法保证某个特定的报文段一定能到达目的地。这意味着，当服务器试图通过包含更大 Window 字段的确认报文段来重新打开窗口时，客户端有可能根本收不到这条消息。客户端可能会断定发生了故障并终止连接。

To prevent this from happening, the client can regularly send special probe segments to the server. The purpose of these probes is to prompt the server to send back a segment containing the current window size. The probe segment can contain either zero or one byte of data, even when the window is closed. The probes will continue to be sent periodically until the window reopens, with the particular implementation determining the rate at which the probes are generated.

为防止这种情况发生，客户端可以定期向服务器发送特殊的探测报文段（probe segments）。这些探测报文段的目的是促使服务器发回一个包含当前窗口大小的报文段。即使在窗口关闭时，探测报文段也可以包含零字节或一字节的数据。在窗口重新打开之前，探测报文段会周期性地持续发送，具体发送频率由各自的实现决定。

> **KEY CONCEPT / 核心概念**
>
> A device that reduces its receive window to zero is said to have closed the window. The other device’s send window is thus closed; it may not send regular data segments. It may, however, send probe segments to check the status of the window, thus making sure it does not miss notification when the window reopens.
>
> 将接收窗口减小到零的设备被称为关闭了窗口。另一台设备的发送窗口因此被关闭，不得再发送常规数据报文段。不过，它可以发送探测报文段来检查窗口状态，从而确保在窗口重新打开时不会错过通知。

When the server decides to reopen the closed window, there is another potential pitfall: opening the window to too small a value. In general, when the receive window is too small, this leads to the generation of many small segments, greatly reducing the overall efficiency of TCP. The next section explores this well-known problem and how it is resolved through changes to the basic sliding window mechanism.

当服务器决定重新打开已关闭的窗口时，还存在另一个潜在的陷阱：将窗口打开到一个过小的值。一般来说，接收窗口过小会导致产生许多小报文段，从而大幅降低 TCP 的整体效率。下一节将探讨这一著名问题，以及如何通过修改基本滑动窗口机制来解决它。

## TCP Silly Window Syndrome / TCP 糊涂窗口综合征

In the description of TCP’s maximum segment size (MSS) parameter in Chapter 48, I explained the trade-off in determining the optimal size of TCP segments. If segments are too large, we risk having them become fragmented at the IP level. If they’re too small, we get greatly reduced performance, because we are sending a small amount of data in a segment with at least 40 bytes of header overhead. We also use up valuable processing time that is required to handle each of these small segments.

在第 48 章描述 TCP 的最大报文段长度（MSS）参数时，我解释了在确定 TCP 报文段最佳大小时所涉及的权衡。如果报文段太大，它们就面临在 IP 层被分片的风险；如果太小，性能又会大幅下降，因为我们在包含至少 40 字节报头开销的报文段中只发送了少量数据。此外，处理每一个这样的小报文段还会耗费宝贵的处理时间。

The MSS parameter ensures that we don’t send segments that are too large; TCP is not allowed to create a segment larger than the MSS. Unfortunately, the basic sliding windows mechanism doesn’t provide any minimum size of segment that can be transmitted. In fact, not only is it possible for a device to send very small, inefficient segments, the simplest implementation of flow control using unrestricted window size adjustments ensures that under conditions of heavy load, window size will become small, leading to significant performance reduction!

MSS 参数确保我们不会发送过大的报文段；TCP 不允许创建大于 MSS 的报文段。不幸的是，基本的滑动窗口机制并未对允许传输的报文段设定任何最小长度。事实上，设备不仅可能发送非常小且低效的报文段，而且采用无限制窗口大小调整的最简单流量控制实现，更是必然会在高负载条件下让窗口变得越来越小，从而导致性能显著下降！

### How Silly Window Syndrome Occurs / 糊涂窗口综合征是如何发生的

To see how the silly window syndrome (SWS) can happen, let’s consider an example that is a variation on the one we’ve been using so far in this section. We’ll assume the MSS is 360 bytes and a client/server pair where the server’s initial receive window is set to this same value, 360. This means the client can send a full-sized segment to the server. As long as the server can keep removing the data from the buffer as fast as the client sends it, we should have no problem. (In reality, the buffer size would normally be larger than the MSS.)

为了看清糊涂窗口综合征（silly window syndrome，SWS）是如何发生的，我们来考察本节目前所用示例的一个变体。假设 MSS 为 360 字节，在一个客户端/服务器连接中，服务器的初始接收窗口也设为相同的值 360。这意味着客户端可以向服务器发送一个全长报文段。只要服务器能够以客户端发送数据的同样速度不断从缓冲区中移出数据，就不会有任何问题。（在现实中，缓冲区大小通常会大于 MSS。）

Now, imagine that instead, the server is bogged down for whatever reason while the client needs to send it a great deal of data. For simplicity, let’s say that the server is able to remove only 1 byte of data from the buffer for every 3 bytes it receives. Let’s say it also removes 40 additional bytes from the buffer during the time it takes for the next client’s segment to arrive. Here’s what will happen:

现在，设想情况相反：服务器因某种原因陷入繁忙，而客户端需要向它发送大量数据。为简单起见，假设服务器每收到 3 字节数据，只能从缓冲区中移出 1 字节数据；同时假设在等待客户端下一个报文段到达的这段时间里，它还能再从缓冲区中移出额外的 40 字节。那么将会发生以下过程：

1. The client’s send window is 360 bytes, and it has a lot of data to send. It immediately sends a 360-byte segment to the server. This uses up its entire send window.
   客户端的发送窗口为 360 字节，并且有大量数据要发送。它立即向服务器发送一个 360 字节的报文段。这用尽了它的整个发送窗口。
2. When the server gets this segment, it acknowledges it. However, it can remove only 120 bytes, so the server reduces the window size from 360 to 120 bytes. It sends this in the Window field of the acknowledgment.
   服务器收到该报文段后对其进行确认。然而，它只能移出 120 字节，因此将窗口大小从 360 字节减小到 120 字节，并将该值填入确认报文的 Window 字段中发出。
3. The client receives an acknowledgment of 360 bytes and sees that the window size has been reduced to 120. It wants to send its data as soon as possible, so it sends off a 120-byte segment.
   客户端收到对 360 字节的确认，并看到窗口大小已减小到 120。它希望尽快发送数据，于是立刻发出了一个 120 字节的报文段。
4. The server has removed 40 more bytes from the buffer by the time the 120-byte segment arrives. The buffer thus contains 200 bytes (240 from the first segment, less the 40 removed). The server is able to immediately process one-third of those 120 bytes, or 40 bytes. This means 80 bytes are added to the 200 that already remain in the buffer, so 280 bytes are used up. The server must reduce the window size to 80 bytes.
   当这 120 字节的报文段到达时，服务器又从缓冲区中移出了 40 字节。因此缓冲区中还有 200 字节（第一个报文段留下的 240 字节减去移出的 40 字节）。服务器能够立即处理这 120 字节中的三分之一，即 40 字节。这意味着缓冲区在原有 200 字节的基础上又增加了 80 字节，总共占用了 280 字节。服务器必须将窗口大小减小到 80 字节。
5. The client will see this reduced window size and send an 80-byte segment.
   客户端看到这一减小的窗口大小后，便会发送一个 80 字节的报文段。
6. The server started with 280 bytes and removed 40, so 240 bytes remain. It receives 80 bytes from the client and removes one-third, so 53 are added to the buffer, which becomes 293 bytes. It reduces the window size to 67 bytes (360 minus 293).
   服务器原有 280 字节，移出 40 字节后剩余 240 字节。它从客户端收到 80 字节并移出三分之一，因此向缓冲区中增加了 53 字节，使其占用达到 293 字节。它将窗口大小减小到 67 字节（360 减去 293）。

This process, which is illustrated in Figure 49-6, will continue for many rounds, with the window size getting smaller and smaller, especially if the server gets even more overloaded. Its rate of clearing the buffer may decrease even more, and the window may close entirely.

图 49-6 所展示的这一过程将持续许多轮，窗口大小会变得越来越小，尤其是当服务器更加过载时。其清空缓冲区的速率可能会进一步下降，窗口甚至可能完全关闭。

Let’s suppose this happens. Now, eventually, the server will remove some of the data from this buffer. Let’s say it removes 40 bytes by the time the first closed-window probe from the client arrives. The server then reopens the window to a size of 40 bytes. The client is still desperate to send data as fast as possible, so it generates a 40-byte segment. And so it goes, with likely all the remaining data passing from the client to the server in tiny segments, until either the client runs out of data or the server clears the buffer more quickly.

假设这种情况真的发生了。最终，服务器会从这个缓冲区中移出一些数据。假设当客户端的第一个关闭窗口探测到达时，服务器移出了 40 字节。于是服务器将窗口重新打开到 40 字节的大小。客户端依然急切地想要尽快发送数据，因此生成了一个 40 字节的报文段。如此往复，其余所有数据很可能都会以微小的报文段从客户端传往服务器，直到客户端没有数据可发，或者服务器加快了清空缓冲区的速度。

Now imagine the worst-case scenario. This time, it is the application process on the server that is overloaded. It is drawing data from the buffer one byte at a time. Every time it removes a byte from the server’s buffer, the server’s TCP opens the window with a window size of exactly 1 and puts this in the Window field in an acknowledgment to the client. The client then sends a segment with exactly one byte, refilling the buffer until the application draws off the next byte.

现在设想最坏的情况：这一次是服务器上的应用程序进程过载了，它每次只从缓冲区中取出一个字节的数据。每当它从服务器缓冲区中移出一个字节，服务器的 TCP 就会将窗口大小精确地打开为 1，并把 1 填入发给客户端的确认报文的 Window 字段中。客户端随后发送一个恰好只有 1 字节的报文段，重新填满缓冲区，直到应用程序取走下一个字节。

None of this represents a failure per se of the sliding window mechanism. It is working properly to keep the server’s receive buffer filled and to manage the flow of data. The problem is that the sliding window mechanism is concerned only with managing the buffer. It doesn’t take into account the inefficiency of the small segments that result when the window size is micromanaged in this way. In essence, by sending small window size advertisements, we are winning the battle but losing the war.

这一切本身并不代表滑动窗口机制发生了故障。它正在正常运行，以保持服务器的接收缓冲区处于填满状态并管理数据流。问题在于，滑动窗口机制只关心缓冲区管理，而没有考虑到以这种方式微调窗口大小所产生的小报文段带来的低效问题。从本质上讲，通过发送很小的窗口大小通告，我们赢了战斗却输了战争。

Early TCP/IP researchers who discovered this phenomenon called it silly window syndrome (SWS), a play on the phrase sliding window system, which expresses their opinion on how it behaves when it gets into this state.

早期发现这一现象的 TCP/IP 研究人员将其称为“糊涂窗口综合征（silly window syndrome，SWS）”，这是对“滑动窗口系统（sliding window system）”这一短语的谐音双关，表达了他们对系统进入这种状态时所表现出的行为的评价。

![Figure 49-6: TCP silly window syndrome (SWS) This diagram shows one example of how the phenomenon known as TCP silly window syndrome can arise. The client is trying to send data as fast as possible to the server, which is very busy and cannot clear its buffers promptly. Each time the client sends data, the server reduces its receive window. The size of the messages the client sends shrinks until it is sending only very small, inefficient segments. Note that in this diagram, I have shown the server’s buffer fixed in position, rather than sliding to the right, as in the other diagrams in this chapter. This way, you can see the receive window decreasing in size more easily. / 图 49-6：TCP 糊涂窗口综合征（SWS） 该图展示了 TCP 糊涂窗口综合征如何产生的一个示例。客户端试图尽可能快地向服务器发送数据，而服务器非常繁忙，无法及时清空缓冲区。客户端每次发送数据，服务器都会减小其接收窗口。客户端发送的报文大小不断缩小，直到最后只发送非常小且低效的报文段。请注意，在此图中我将服务器的缓冲区位置固定了下来，而不是像本章其他图那样向右滑动。这样你就能更容易地看出接收窗口在不断变小。](images/fig_49_6.png)

The examples discussed show how SWS can be caused by the advertisement of small window sizes by a receiving device. It is also possible for SWS to happen if the sending device isn’t careful about how it generates segments for transmission, regardless of the state of the receiver’s buffers. For example, suppose the client TCP in the example shown in Figure 49-6 was receiving data from the sending application in blocks of 10 bytes at a time. However, the sending TCP was so impatient to get the data to the client that it took each 10-byte block and immediately packaged it into a segment, even though the next 10-byte block was coming shortly thereafter. This would result in a needless swarm of inefficient 10-byte segments.

上述示例展示了接收设备通告过小的窗口如何导致 SWS。无论接收方缓冲区的状态如何，如果发送设备在生成待传输报文段时不够谨慎，同样可能会发生 SWS。例如，假设图 49-6 示例中的客户端 TCP 每次以 10 字节的数据块从发送应用程序接收数据。然而，发送方 TCP 迫不及待地想要把数据发给对方，于是把每个 10 字节的数据块都立刻打包成一个报文段，尽管下一个 10 字节的数据块紧接着就要到达。这将会产生大量毫无必要的、低效的 10 字节报文段。

> **KEY CONCEPT / 核心概念**
>
> The basic TCP sliding window system sets no minimum size on transmitted segments. Under certain circumstances, this can result in a situation where many small, inefficient segments are sent, rather than a smaller number of large ones. Affectionately termed silly window syndrome (SWS), this phenomenon can occur either as a result of a recipient advertising window sizes that are too small or a transmitter being too aggressive in immediately sending out very small amounts of data.
>
> 基本的 TCP 滑动窗口系统并未对传输报文段设置最小长度限制。在某些情况下，这可能导致发送大量小型低效的报文段，而不是少量较大的报文段。这一现象被戏称为“糊涂窗口综合征（SWS）”，它既可能是由于接收方通告了过小的窗口大小所致，也可能是由于发送方过于激进、立即发送极少量数据所致。

## Silly Window Syndrome Avoidance Algorithms / 糊涂窗口综合征避免算法

Since SWS is caused by the basic sliding window system not paying attention to the result of decisions that create small segments, dealing with SWS is conceptually simple: Change the system so that we avoid small window size advertisements, and at the same time, also avoid sending small segments. Since both the sender and recipient of data contribute to SWS, changes are made to the behavior of both to avoid SWS. These changes are collectively termed SWS avoidance algorithms.

既然 SWS 是由基本滑动窗口系统忽视了会产生小报文段的决策后果所引起的，那么解决 SWS 在概念上就很简单：修改系统，使我们既避免通告过小的窗口，同时也避免发送过小的报文段。由于数据的发送方和接收方都会促成 SWS，因此需要同时改变双方的行为来避免它。这些改变统称为 **SWS 避免算法**。

### Receiver SWS Avoidance / 接收方 SWS 避免

Let’s start with SWS avoidance by the receiver. As we saw in the previous example, the receiver contributed to SWS by reducing the size of its receive window to smaller and smaller values. This caused the right edge of the sender’s send window to move by ever-smaller increments, leading to smaller and smaller segments. To avoid SWS, we simply make the rule that the receiver may not update its advertised receive window in such a way that this leaves too little usable window space on the part of the sender. In other words, we restrict the receiver from moving the right edge of the window by too small an amount. The usual minimum that the edge may be moved is either the value of the MSS parameter or one-half the buffer size, whichever is less.

我们先来看接收方的 SWS 避免。正如在前面的示例中所看到的，接收方通过将接收窗口越调越小促成了 SWS。这导致发送方发送窗口的右边缘以越来越小的增量向右移动，从而产生了越来越小的报文段。为了避免 SWS，我们只需制定一条规则：接收方不得以导致发送方可用窗口空间过小的方式更新其通告的接收窗口。换言之，我们限制接收方不要将窗口的右边缘移动太小的幅度。通常允许移动的最小值为 MSS 参数的值或缓冲区大小的一半，以二者中较小者为准。

Let’s see how we might use this in the example shown in Figure 49-6. When the server receives the initial 360-byte segment from the client and can process only 120 bytes, it does not reduce the window size to 120. It reduces it all the way to zero, closing the window. It sends this back to the client, which will then stop and not send a small segment. Once the server has removed 60 more bytes from the buffer, it will now have 180 bytes free, half the size of the buffer. It now opens the window up to 180 bytes in size and sends the new window size to the client.

我们来看看在图 49-6 所示的示例中如何应用这一规则。当服务器收到来自客户端的初始 360 字节报文段且只能处理 120 字节时，它不会将窗口大小减小到 120，而是将其一路减小到 0，直接关闭窗口。它把这个值发回给客户端，客户端随后就会停止发送，而不会发出小报文段。一旦服务器从缓冲区中又移出了 60 字节，它就有了 180 字节的空闲空间，恰好是缓冲区大小的一半。此时它将窗口打开到 180 字节，并将这一新的窗口大小发送给客户端。

It will continue to advertise only either 0 bytes or 180 or more bytes, not smaller values in between. This seems to slow down the operation of TCP, but it really doesn’t. Because the server is overloaded, the limiting factor in overall performance of the connection is the rate at which the server can clear the buffer. We are just exchanging many small segments for a few larger ones.

此后它将一直只通告 0 字节，或者 180 字节及以上的大小，而不会通告介于二者之间的较小值。这看起来似乎减慢了 TCP 的运行速度，但其实并没有。因为服务器已处于过载状态，连接整体性能的瓶颈在于服务器清空缓冲区的速率。我们只是把许多小报文段换成了少量较大的报文段而已。

### Sender SWS Avoidance and Nagle’s Algorithm / 发送方 SWS 避免与 Nagle 算法

SWS avoidance by the sender is accomplished generally by imposing “restraint” on the part of the transmitting TCP. Instead of trying to immediately send data as soon as we can, we wait to send it until we have a segment of a reasonable size. The specific method for doing this is called Nagle’s algorithm, named for its inventor, John Smith. (Just kidding, it was John Nagle.) Simplified, this algorithm works as follows:

发送方的 SWS 避免通常是通过对发送端 TCP 施加“克制”来实现的。我们不再试图一有数据就立刻发送，而是等待积累到合理大小的报文段再发送。实现这一目标的具体方法称为 **Nagle 算法（Nagle’s algorithm）**，以其发明者 John Smith 的名字命名（开个玩笑，是 John Nagle）。简化来看，该算法的工作方式如下：

- As long as there is no unacknowledged data outstanding on the connection, as soon as the application wants, data can be immediately sent. For example, in the case of an interactive application like Telnet, a single keystroke can be pushed in a segment.
  只要连接上没有尚未确认的数据，应用程序一有需要，数据就可以立即发送。例如，对于像 Telnet 这样的交互式应用程序，单次按键就可以放入一个报文段中立即推送出去。
- While there is unacknowledged data, all subsequent data to be sent is held in the transmit buffer and not transmitted until either all the unacknowledged data is acknowledged or we have accumulated enough data to send a full-sized (MSS-sized) segment. This applies even if a push is requested by the user.
  当存在尚未确认的数据时，所有后续待发送的数据都会暂存在发送缓冲区中，直到所有未确认的数据都得到确认，或者我们已经积累了足够发送一个全长（MSS 大小）报文段的数据为止，否则不予发送。即使应用程序请求了推送（push）操作，这条规则依然适用。

This might seem strange, especially the part about buffering data despite a push request! You might think this would cause applications like Telnet to break. In fact, Nagle’s algorithm is a very clever method that suits the needs of both low-data-rate interactive applications like Telnet and high-bandwidth file-transfer applications.

这看起来可能有些奇怪，尤其是即使收到推送请求也要缓冲数据的部分！你可能会觉得这会导致像 Telnet 这样的应用程序无法正常工作。事实上，Nagle 算法是一种非常巧妙的方法，能够同时满足像 Telnet 这样的低数据速率交互式应用和高带宽文件传输应用的需求。

If you are using something like Telnet where the data is arriving very slowly (humans are very slow compared to computers), the initial data (first keystroke) can be pushed right away. The next keystroke must wait for an acknowledgment, but this will probably come reasonably soon relative to how long it takes to hit the next key. In contrast, more conventional applications that generate data in large amounts will automatically have the data accumulated into larger segments for efficiency.

如果你正在使用像 Telnet 这样数据到达非常缓慢的应用（与计算机相比，人类的操作非常慢），初始数据（第一次按键）可以立即推送出去。下一次按键必须等待确认，但相对于敲击下一个键所需的时间而言，确认很可能很快就会到达。相比之下，产生大量数据的常规应用程序则会自动将数据积累成更大的报文段以提高效率。

Nagle’s algorithm is actually far more complex than this description, but this section is already getting too long. RFC 896 discusses it in (much) more detail.

实际上，Nagle 算法比这里的描述要复杂得多，但本节已经篇幅过长了。RFC 896 对其进行了（详尽得多的）讨论。

> **KEY CONCEPT / 核心概念**
>
> Modern TCP implementations incorporate a set of SWS avoidance algorithms. When receiving, devices are programmed not to advertise very small windows, waiting instead until there is enough room in the buffer for one of a reasonable size. Transmitters use Nagle’s algorithm to ensure that small segments are not generated when there are unacknowledged bytes outstanding.
>
> 现代 TCP 实现包含了一套 SWS 避免算法。在接收端，设备被编程为不通告过小的窗口，而是等待缓冲区中有足够空间容纳一个合理大小的窗口；在发送端，设备使用 Nagle 算法来确保在尚有未确认字节时不会生成小报文段。

## TCP Congestion Handling and Congestion Avoidance Algorithms / TCP 拥塞处理与拥塞避免算法

By changing the window size that a device advertises to a peer on a TCP connection, the device can increase or decrease the rate at which its peer sends it data. This is how the TCP sliding window system implements flow control between the two connected devices. We’ve seen how this works in this chapter, including the changes required to the basic mechanism to ensure performance remains high by reducing the number of small segments sent.

通过更改设备在 TCP 连接上向对端通告的窗口大小，设备可以提高或降低对端向其发送数据的速率。这就是 TCP 滑动窗口系统在两台相连设备之间实现流量控制的方式。我们在本章中已经了解了它的工作原理，包括为减少小报文段发送数量、保持高性能而需要对基本机制所做的更改。

Flow control is a very important part of regulating the traffic flow between devices, but it is limited in the following respect: It considers only what is going on within each of the devices on the connection, and not what is happening in devices between them. In fact, this “self-centeredness” is symptomatic of architectural layering. Since we are dealing with how TCP works between a typical server and client at layer 4, we don’t worry about how data gets between them; that’s the job of IP at layer 3.

流量控制是调节设备间流量非常关键的一环，但它在以下方面存在局限性：它只考虑连接两端设备内部正在发生的事情，而不考虑它们之间的中间设备正在发生什么。事实上，这种“以自我为中心”的特性正是分层架构的典型特征。因为我们处理的是第 4 层 TCP 在典型服务器和客户端之间的工作方式，所以我们不关心数据是如何在两者之间传输的——那是第 3 层 IP 的职责。

### Congestion Considerations / 拥塞考量

In practice, what is going on at layer 3 can be quite important. Considered from an abstract point of view, our server and client may be connected directly using TCP, but all the segments we transmit are carried across an internetwork of networks and routers between them. These networks and routers are also carrying data from many other connections and higher-layer protocols. If the internetwork becomes very busy, the speed at which segments are carried between the endpoints of our connection will be reduced, and they could even be dropped. This is called congestion.

在实践中，第 3 层发生的情况可能至关重要。从抽象角度看，我们的服务器和客户端似乎是通过 TCP 直接相连的，但我们传输的所有报文段都要穿越二者之间由众多网络和路由器组成的互联网。这些网络和路由器同时也在承载着许多其他连接和高层协议的数据。如果互联网变得非常繁忙，报文段在我们连接两端之间传输的速度就会下降，甚至可能被丢弃。这就是所谓的**拥塞（congestion）**。

Again, at the TCP level, there is no way to directly comprehend what is causing congestion or why. It is perceived simply as inefficiencies in moving data from one device to another, through the need for some segments to be retransmitted. However, even though TCP is mostly oblivious to what is happening on the internetwork, it must be smart enough to understand how to deal with congestion and not exacerbate it.

同样，在 TCP 层面，无法直接理解拥塞的原因。它只是通过某些报文段需要重传这一现象，将其感知为在设备之间移动数据时出现的效率低下。然而，尽管 TCP 对互联网上正在发生的事情几乎一无所知，但它必须足够聪明，懂得如何应对拥塞而不是加剧拥塞。

Recall that each segment that is transmitted is placed in the retransmission queue with a retransmission timer. Now, suppose congestion dramatically increased on the internetwork, and there were no mechanisms in place to handle congestion. Segments would be delayed or dropped, which would cause them to time out and be retransmitted. This would increase the amount of traffic on the internetwork between our client and server. Furthermore, there might be thousands of other TCP connections behaving similarly. Each would keep retransmitting more and more segments, increasing congestion further, leading to a vicious circle. Performance of the entire internetwork would decrease dramatically, resulting in a condition called congestion collapse.

回想一下，每个已发送的报文段都会连同一个重传计时器一起放入重传队列中。现在，假设互联网上的拥塞急剧加剧，并且没有任何应对拥塞的机制。报文段将会被延迟或丢弃，导致它们超时并被重传。这会增加客户端和服务器之间互联网上的流量。不仅如此，还可能有成千上万个其他 TCP 连接也在采取同样的行为。每个连接都会不断重传越来越多的报文段，进一步加剧拥塞，从而形成恶性循环。整个互联网的性能将急剧下降，最终导致一种称为**拥塞崩溃（congestion collapse）**的状态。

The message is clear: TCP cannot just ignore what is happening on the internetwork between its connection endpoints. To this end, TCP includes several specific algorithms that are designed to respond to congestion or avoid it in the first place. Many of these techniques can be considered, in a way, to be methods by which a TCP connection is made less selfish; that is, it tries to take into account the existence of other users of the internetwork over which it operates. While no single connection by itself can solve congestion of an entire internetwork, having all devices implement these measures collectively reduces congestion due to TCP.

传递出的信息非常明确：TCP 不能对连接两端之间的互联网上发生的事情视而不见。为此，TCP 包含了几种专门的算法，旨在响应拥塞或从一开始就避免拥塞。在某种意义上，这些技术中的许多都可以被视为让 TCP 连接变得不那么“自私”的方法——也就是说，它试图顾及其所运行互联网上的其他用户。虽然单凭任何一条连接本身无法解决整个互联网的拥塞，但让所有设备都实现这些措施，就能共同减少由 TCP 引发的拥塞。

The first issue is that we need to know when congestion is taking place. By definition, congestion means intermediate devices—routers—are overloaded. Routers respond to overloading by dropping datagrams. When these datagrams contain TCP segments, the segments don’t reach their destination, and they are therefore left unacknowledged and will eventually expire and be retransmitted. This means that when a device sends TCP segments and does not receive acknowledgments for them, it can be assumed that, in most cases, they have been dropped by intermediate devices due to congestion. By detecting the rate at which segments are sent and not acknowledged, a TCP device can infer the level of congestion on the network between itself and its TCP connection peer.

首要问题是我们需要知道拥塞何时正在发生。根据定义，拥塞意味着中间设备——路由器——过载了。路由器对过载的响应是丢弃数据报。当这些数据报包含 TCP 报文段时，报文段无法到达目的地，因此得不到确认，最终会超时并被重传。这意味着，当设备发送 TCP 报文段却未收到确认时，在大多数情况下可以假定它们是因拥塞而被中间设备丢弃的。通过检测已发送但未获确认的报文段比例，TCP 设备便可以推断出自身与 TCP 连接对端之间的网络拥塞程度。

### TCP Congestion-Handling Mechanisms / TCP 拥塞处理机制

After getting information about congestion, we must then decide what to do with that information. The main TCP standard, RFC 793, includes very little information about TCP congestion-handling issues. That is because early versions of TCP based solely on this standard didn’t include congestion-handling measures. Problems with these early implementations led to the discovery that congestion was an important issue. The measures used in modern devices were developed over the years, and eventually documented in RFC 2001, “TCP Slow Start, Congestion Avoidance, Fast Retransmit, and Fast Recovery Algorithms.”

获取到有关拥塞的信息后，我们必须决定如何利用这些信息。主要的 TCP 标准 RFC 793 中几乎没有包含有关 TCP 拥塞处理问题的信息。这是因为早期仅基于该标准的 TCP 版本并没有包含拥塞处理措施。这些早期实现中出现的问题促使人们发现拥塞是一个至关重要的问题。现代设备中使用的这些措施是经过多年发展而来的，最终记录在 RFC 2001《TCP 慢启动、拥塞避免、快重传和快恢复算法》中。

> **KEY CONCEPT / 核心概念**
>
> TCP flow control is an essential part of regulating the traffic flow between TCP devices, but takes into account only how busy the two TCP endpoints are. It is also important to take into account the possibility of congestion of the networks over which any TCP session is established, which can lead to inefficiency through dropped segments. To deal with congestion and avoid contributing to it unnecessarily, modern TCP implementations include a set of Congestion Avoidance algorithms that alter the normal operation of the sliding window system to ensure more efficient overall operation.
>
> TCP 流量控制是调节 TCP 设备间流量不可或缺的部分，但它仅考虑了 TCP 两个端点的繁忙程度。同样重要的是要考虑到建立任何 TCP 会话所经网络发生拥塞的可能性，这可能会因丢弃报文段而导致效率低下。为了应对拥塞并避免不必要地加剧拥塞，现代 TCP 实现包含了一套拥塞避免算法，这些算法改变了滑动窗口系统的正常运行方式，以确保整体运行更加高效。

RFC 2001 refers to four algorithms: Slow Start, Congestion Avoidance, Fast Retransmit, and Fast Recovery. In practice, these features are all related to each other. Slow Start and Congestion Avoidance are distinct algorithms but are implemented using a single mechanism, involving the definition of a congestion window that limits the size of transmissions and whose size is increased or decreased depending on congestion levels. Fast Retransmit and Fast Recovery are implemented as changes to the mechanism that implements Slow Start and Congestion Avoidance.

RFC 2001 提到了四种算法：慢启动（Slow Start）、拥塞避免（Congestion Avoidance）、快重传（Fast Retransmit）和快恢复（Fast Recovery）。在实践中，这些特性彼此密切相关。慢启动和拥塞避免是两种不同的算法，但它们通过同一个机制实现——定义一个用于限制传输量的拥塞窗口（congestion window），其大小根据拥塞程度增大或减小。快重传和快恢复则是作为对实现慢启动和拥塞避免的机制的修改来实现的。

The following sections provide simplified summaries of how these algorithms work. My goal is simply to help you get a feel for how congestion is handled in TCP in general terms.

接下来的几小节提供了这些算法工作原理的简化概述。我的目的仅仅是帮助你从总体上感受 TCP 是如何处理拥塞的。

> **NOTE / 注意**
>
> Congestion handling is a rather complex process. If you want to learn more, RFC 2001 contains the technical details, showing how each of the algorithms is implemented in each device.
>
> 拥塞处理是一个相当复杂的过程。如果你想了解更多，RFC 2001 包含了详细的技术细节，展示了每种算法在各个设备中是如何实现的。

### Slow Start / 慢启动

In the original implementation of TCP, as soon as a connection was established between two devices, they could each go “hog wild,” sending segments as fast as they liked as long as there was room in the other device’s receive window. In a busy internetwork, the sudden appearance of a large amount of new traffic could exacerbate any existing congestion. To alleviate this, modern TCP devices are restrained in the rate at which they initially send segments.

在最初的 TCP 实现中，只要两台设备之间建立了连接，只要对方的接收窗口中还有空间，它们就可以各自“肆无忌惮”地以任意最快速度发送报文段。在繁忙的互联网中，大量新流量的突然出现可能会加剧现有的拥塞。为缓解这一问题，现代 TCP 设备会限制其初始发送报文段的速率。

Each sender is at first restricted to sending only an amount of data equal to one full-sized segment—that is, equal to the MSS value for the connection. Each time an acknowledgment is received, the amount of data the device can send is increased by the size of another full-sized segment. Thus, the device starts slow in terms of how much data it can send, with the amount it sends increasing until either the full window size is reached or congestion is detected on the link. In the latter case, the Congestion Avoidance feature, described next, is used.

每个发送方最初被限制为只能发送相当于一个全长报文段的数据量——即等于该连接的 MSS 值。每收到一个确认，设备可以发送的数据量就会增加另一个全长报文段的大小。因此，设备在可发送的数据量上起步较慢，随着确认的到来逐渐增大发送量，直到达到完整窗口大小或在链路上检测到拥塞为止。在后一种情况下，就会启用接下来描述的拥塞避免功能。

### Congestion Avoidance / 拥塞避免

When potential congestion is detected on a TCP link, a device responds by throttling back the rate at which it sends segments. A special algorithm is used that allows the device to drop the rate at which segments are sent quickly when congestion occurs. The device then uses the Slow Start algorithm to gradually increase the transmission rate back up again to try to maximize throughput without congestion occurring again.

当在 TCP 链路上检测到潜在拥塞时，设备会通过降低发送报文段的速率来进行响应。它使用一种专门的算法，在拥塞发生时能够迅速降低报文段的发送速率。然后，设备使用慢启动算法再次逐步提高传输速率，以尝试在不重新引发拥塞的前提下最大化吞吐量。

### Fast Retransmit / 快重传

We’ve already seen in our look at TCP segment retransmission that when segments are received by a device out of order (noncontiguously), the recipient will acknowledge only the ones received contiguously. The Acknowledgment Number field will specify the sequence number of the byte it expects to receive next. So, in the example given in that section, Segments 1 and 2 were acknowledged, while Segment 4 was not because Segment 3 was not received.

在前面查看 TCP 报文段重传时我们已经了解到，当设备乱序（不连续地）收到报文段时，接收方只会确认连续收到的报文段。Acknowledgment Number（确认号）字段将指明它期望下一个收到的字节的序列号。因此，在那一节给出的示例中，报文段 1 和 2 得到了确认，而报文段 4 没有得到确认，因为报文段 3 尚未收到。

It is possible for a TCP device to respond with an acknowledgment when it receives an out-of-order segment, simply reiterating that it is stuck waiting for a particular byte number. So, when the client in that example receives Segment 4 and not Segment 3, it could send back an acknowledgment saying, “I am expecting the first byte of Segment 3 next.”

TCP 设备在收到乱序报文段时可以回复一个确认，仅仅重申它仍卡在那里等待某个特定的字节编号。因此，在那个示例中，当客户端收到了报文段 4 而没收到报文段 3 时，它可以发回一个确认，表示：“我接下来期望收到报文段 3 的第一个字节。”

Now, suppose this happens over and over. The server, not realizing that Segment 3 was lost, sends Segments 5, 6, and so on. Each time a segment is received, the client sends back an acknowledgment specifying the first byte number of Segment 3. Eventually, the server can reasonably conclude that Segment 3 is lost, even if its retransmission timer has not expired.

现在，假设这种情况一再发生。服务器没有意识到报文段 3 已丢失，继续发送报文段 5、6 等。每收到一个报文段，客户端就发回一个指明报文段 3 首字节编号的确认。最终，即使重传计时器尚未超时，服务器也可以合理地得出结论：报文段 3 已经丢失了。

The Fast Retransmit feature dictates that if three or more of these acknowledgments are received, all saying, “I want the segment starting with byte N,” then it’s probable that the segment starting with byte N has been lost, usually because it was dropped due to congestion. In this case, the device will immediately retransmit the missing segment, without going through the normal retransmission queue process. This improves performance by eliminating delays that would suspend effective data flow on the link.

快重传（Fast Retransmit）特性规定：如果收到三个或更多这样的确认，全都表示“我需要从字节 N 开始的报文段”，那么从字节 N 开始的报文段很可能已经丢失，通常是因拥塞而被丢弃的。在这种情况下，设备会立即重传缺失的报文段，而无需走正常的重传队列超时流程。这通过消除会导致链路有效数据流中断的延迟，提高了性能。

### Fast Recovery / 快恢复

When Fast Retransmit is used to resend a lost segment, the device using it performs Congestion Avoidance, but does not use Slow Start to increase the transmission rate back up again. The rationale for this is that since multiple ACKs were received by the sender, all indicating receipt of out-of-order segments, this indicates that several segments have already been removed from the flow of segments between the two devices. For efficiency reasons, then, the transmission rate can be increased more quickly than when congestion occurs in other ways. This improves performance compared to using the regular Congestion Avoidance algorithm after Fast Retransmit.

当使用快重传重新发送丢失的报文段时，使用它的设备会执行拥塞避免，但不会使用慢启动来重新提高传输速率。其原理在于：既然发送方收到了多个重复确认，它们都表明收到了乱序的报文段，这就说明已经有若干报文段从两台设备之间的报文段流中移出了。因此，出于效率考虑，传输速率可以比在其他拥塞情况下恢复得更快。与在快重传之后使用常规拥塞避免算法相比，这提升了性能。
