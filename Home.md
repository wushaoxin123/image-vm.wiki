# 虚拟机技术与软件综述
## 摘要
&emsp;&emsp;虚拟机指通过软件模拟的具有完整硬件系统功能的，在计算机中创建虚拟机时，需要将实体机的部分硬盘和内存容量作为虚拟机的硬盘和内存容量。每个虚拟机都有独立的CMOS、硬盘和操作系统，可以像使用实体机一样对虚拟机进行操作。虚拟机软件可以在一台物理计算机上模拟出一台或多台虚拟的计算机。这种技术给一些需要在真实计算机环境下才能实现的课程带来极大的便捷，无需破坏真实的计算机环境就可以完成仿真实操。
## Abstract
&emsp;&emsp;irtual machine refers to a complete hardware system function simulated by software. When a virtual machine is created in a computer, part of the hard disk and memory capacity of the physical machine need to be taken as the hard disk and memory capacity of the virtual machine. Each virtual machine has its own CMOS, hard disk and operating system, which can operate on the virtual machine as if it were a physical machine. Virtual machine software can simulate one or more virtual computers on one physical computer. This technology brings great convenience to some courses which need to be realized in the real computer environment. Without destroying the real computer environment, the simulation can be completed.
# 一、引言
&emsp;&emsp;虚拟机是充当虚拟计算机的程序。虚拟机在当前操作系统(主机操作系统)上运行，并向用户操作系统提供虚拟硬件。用户操作系统可以运行在主机操作系统上的窗口中，就像计算机上的任何其他程序一样。可以说，从用户操作系统的角度来看，虚拟机是一台真实的物理计算机。虚拟机的仿真引擎(称为管理程序)处理虚拟硬件，包括CPU、内存、硬盘驱动器、网络接口和其他设备。虚拟机管理程序提供的虚拟硬件设备映射到物理机器上的实际硬件，表现为虚拟机的虚拟硬盘存储在硬盘驱动器上的文件中。可以在系统上安装多台虚拟机，且只受到提供的存储量的限制。一旦安装了多个操作系统，就可以打开虚拟机程序并选择要引导的虚拟机，一般用户只需能通过启动操作系统，并在主机操作系统上的一个窗口中即可运行。
# 二、虚拟机技术发展综述
## 2.1 起源
&emsp;&emsp;1959年6月，Christopher Strachey 发表了一篇学术论文，名为《 Time Sharing in Large Fast Computers 》，他在文中提出了资源虚拟化的基本概念，这篇文章也被认为是虚拟技术的最早论述。  
&emsp;&emsp;计算机虚拟机技术最初始的目的是用在昂贵的大型机上，为上层多个应用程序提供复用一个大型机的途径。大型机上的虚拟分区技术也可以追溯到上世纪六、七十年代。上世纪60年代，IBM公司研究了一种技术允许用户在一台大型机上运行多个系统，让用户尽可能地充分利用昂贵的大型机资源。最早使用虚拟技术的是IBM 7044 计算机，它的实现基于MIT为IBM 计算机开发的分时系统CTSS和曼彻斯特大学的Atlas 超级计算机项目。
## 2.2 发展
&emsp;&emsp;虚拟机技术的发展一般分为以下几个阶段：
![](https://github.com/wushaoxin123/image-vm/raw/master/images/image002.jpg)
* 第一个阶段是硬件虚拟化，最初虚拟机技术的应用和发展源于大型机对分时系统的需求。这种通过硬件的方式来生成多个可以运行独立操作系统软件的虚拟机实例，解决了早期大型计算机只能单任务处理而不能分时多任务处理的问题。这种虚拟机技术是基于硬件设备来实现的，它是一种对计算机或操作系统的虚拟化，能够对用户隐藏真实的计算机硬件，表现出另一个抽象的计算平台。

* 第二个阶段是全虚拟化，指虚拟机模拟了完整的底层硬件，包括处理器、物理内存、时钟、外设等，使得为原始硬件设计的操作系统或其它系统软件完全不做任何修改就可以在虚拟机中运行。在虚拟机生成这些特殊的指令时将它们 “困住”，然后将它们转换成可虚拟化的安全指令，同时保证其他所有的指令不受到干扰地执行。这样就产生了一种与主机硬件匹配并保持软件完全兼容性的高性能虚拟机。

* 第三个阶段是半虚拟化，是一种通过修改 Guest OS 部分访问特权状态的代码以便直接与虚拟机交互的技术。相较于全虚拟化，半虚拟化 VMM 只需要模拟部分底层硬件。由于不需要产生额外的异常和模拟部分硬件执行流程，半虚拟化可以大幅度提高性能。

* 第四个阶段是基于硬件辅助的全虚拟化，Intel-VT和 AMD-V 是目前 x86 平台上可用的两种硬件辅助虚拟机技术。如果 CPU 本身就为 VMM 提供了便利，就可以从根本上解决由于花费太多精力捕获CPU异常并模拟CPU行为，而引起的全虚拟化性能低的问题。通过引入硬件技术，将使虚拟机技术更接近物理机的速度。

* 第五个阶段是操作系统虚拟化（容器），在传统操作系统中，所有用户的进程本质上是在同一个操作系统的实例中运行，因此内核或应用程序的缺陷可能影响到其它进程。操作系统虚拟化（OS-level virtualization） 是一种在服务器操作系统中使用的、没有 VMM 层的轻量级虚拟化技术，内核通过创建多个虚拟的操作系统实例（内核和库）来隔离不同的进程（容器），不同实例中的进程完全不了解对方的存在。

## 2.3 现状
&emsp;&emsp;现在的虚拟机是通过软件的形式来模拟一套完整的计算机硬件系统，它具有实际计算机完整的功能。我们可以在这台虚拟的计算机上安装任何操作系统，在系统上独立安装运行软件，保存数据，拥有自己的独立桌面，可以进行任何与本机系统完全一致的操作，而不会对本机真实的系统产生任何影响。
&emsp;&emsp;在实际应用中，除了金融业、制造业、政府部门和科研领域的用户，许多用户对服务器整合、虚拟技术并不十分清晰。在当前国内服务器市场，虚拟化的技术趋势与实际应用还存在较大差距。以下是对虚拟机技术应用较好的行业的简要分析。
* 1、银行类用户

&emsp;&emsp;在虚拟化技术应用上最为积极。银行是国内最早使用大型主机和小型机的行业，在应用上得到的技术支持最多，对于虚拟技术较为熟悉，期待程度和应用评价也最高。特点在于对成本敏感度低，对虚拟技术的安全性和使用效率关注度高。
* 2、政府部门类用户

&emsp;&emsp;对虚拟技术的应用虽然不如银行用户那样熟悉，但通过技术人员的努力，仍能以最低的TCO(Total Cost of Ownership, 总体拥有成本 )获得最多的计算性能。他们的特点是对预算较敏感，对系统效率提高感兴趣。
* 3、科研单位

&emsp;&emsp;随着数据计算量的加大，需要使用虚拟技术来提高系统使用效率。这类用户对预算敏感度高，对虚拟技术本身倒并不是特别了解。
* 4、计算中心

&emsp;&emsp;如国家气象中心，大多采用高性能计算机集群，对计算性能和系统稳定性要求很高，对系统管理控制方面要求较多，对预算敏感度低。

&emsp;&emsp;总体而言，与北美和欧洲相对广泛的虚拟技术应用状况相比，国内在虚拟技术应用水平上还存在较大差距。
# 三、虚拟机技术在工业和学术界的先进代表
## 3.1研究机构
&emsp;&emsp;VMware、citrix、微软等公司是虚拟化技术的先行者。
* **Vmware**

&emsp;&emsp;Vmware作为服务器虚拟化的老大，为了拉动其虚拟服务器的销售，并扩大产品线，也有自己的桌面虚拟化产品View。其后台架构在Vmware Sphere上，虚拟机的远程反问使用了微软的RDP协议，而应用虚拟化方面，兼并了原名Thin install的厂商，现在更名叫Thin app。实现了与Citrix类似的架构体系。View 4是 VMware公司推出的一款专门用于实现桌面虚拟化的解决方案，基于VMware vSphere部署。它不仅提供了丰富、灵活的桌面用户体验，还显著地提高了安全性、性能、可伸缩性和可管理性。  View 4可以灵活、按需、快速地配置数以千计的桌面和应用程序，并能够从单一控制台管理数以万计的桌面。View 4还具备企业级的可用性、灾难恢复、故障转移和可伸缩性。
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![](https://github.com/wushaoxin123/image-vm/raw/master/images/image004.jpg)


