## 一、OpenvSwitch 架构

Open vSwitch是在开源的Apache2.0许可下的产品级质量的多层虚拟交换标准！它旨在通过编程扩展，使庞大的网络自动化（配置、管理、维护），同时还支持标准的管理接口和协议。

![image](https://github.com/lin546/sdn-project/assets/23090371/4f30fb19-e043-4f28-ab9c-1b56c052f7b1)


1、OVS 的角色

在SDN的架构下，ovs作为 SDN交换机，向上连接控制器，向下连接主机。并且Open vSwitch交换机是能够与真是物理交换机通信，相互交流数据。

![image](https://github.com/lin546/sdn-project/assets/23090371/a630ba75-183c-42cf-bc87-6afc56fa701c)


2、OVS 架构

架构图1：

![image](https://github.com/lin546/sdn-project/assets/23090371/28e69070-0946-4ad9-a328-2cace8213721)


架构图2：

![image](https://github.com/lin546/sdn-project/assets/23090371/ae67bacc-e81c-40c6-8893-8cc8368b489b)


从整体上看，OVS 架构分为内核空间、用户空间、配置管理层3个部分。

（1）OVS 内核空间（包含 Datapath 和流表）

● Datapath：主要负责实际的数据分组处理，它同时与 ovs-vswitchd 和流表保持关联，使 OVS 上层可以对数据分组处理进行控制。
● 流表中存储着分组处理的依据——流表项，它知道Datapath做出正确的分组处理判断，同时还与ovs-vswitchd上下关联，是OVS上层对底层分组处理过程进行管理的接口。

（2）OVS 用户空间（包含 ovs-vswitchd 和 ovsdb）

● ovs-vswitchd:ovs守护进程，负责检索和更新数据库信息，并根据数据库中的配置信息维护和管理OVS。
● ovsdb-server：VS轻量级的数据库服务器的服务程序，直接管理ovsdb，与ovsdb通信进行数据库的增删改查操作。同时负责向vswitchd提供操作ovsdb的能力。
● ovs-db:开放虚拟交换机数据库是一种轻量级的数据库，用于管理OVS的配置信息，主要负责保存OVS配置信息和数据流信息等。它是一个JSON文件，默认路径:/etc/openvswitch/conf.db;

3、OVS 管理工具

● ovs-vsctl:查询与配置OVS数据库的实用工具，用于查询或者变更vswitchd的配置信息，该工具会直接更新ovsdb数据库。
● ovs-dpctl:管理OVS Datapath的实用工具，用来配置vswitch内核模块，控制数据分组的转发规则。用户使用该工具可以创建、修改和删除Datapath。
● ovs-appctl：发送命令消息到ovs-vswithchd, 查看不同模块状态。
● ovs-ofctl：Openflow交换机的命令行管理工具，用于管理与配置OVS作为OpenFLow交换机时的各种参数。用户使用该工具时可以查询或修改OpenFlow交换机的专改、配置和流表项等信息。

4、OVS 中数据分组的转发机制

作为数据转发设备，OVS的最主要功能是数据分组处理，它对数据分组的处理过程视情况可分为以下两个步骤：

● 第一步是由内核空间的 Datapath 尝试直接对数据分组进行转发操作
● 第二部是由内核空间和用户空间的协同工作进行分组处理。

举例，当数据分组到达OVS后，首先将数据分组头信息与OVS内核空间中流表的表项进行匹配，查找与之对应的表项。如果查找到匹配的表项则根据表项中的规定进行分组处理，如果流表中没有匹配项，则需要由用户空间完成整个分组处理过程。

5、内部模块及其关联关系

OVS数据通路的内部模块
![image](https://github.com/lin546/sdn-project/assets/23090371/00634ca3-dfa5-4d57-b4d5-5e35bbdd28de)


基于DPDK加速的OpenvSwitch的软件架构
![image](https://github.com/lin546/sdn-project/assets/23090371/3f827476-f6ea-47f5-8a0b-e04d7838a748)

## 二、OpenvSwitch 常用命令
OpenvSwitch的操作命令有若干个，其中比较重要的有

● ovs-vsctl：获取或者更改 ovs-vswitchd 的配置信息，此工具操作的时候会更新ovsdb-server中的数据库
● ovs-ofctl：操作交换机里的流表
● ovsdb-tool：对ovsdb数据库操作，不经过ovsdb-server模块

1、ovs-vsctl
前面已经介绍过了ovs-ovsctl命令是对交换机上网桥和端口等信息进行配置的命令。这里首先需要说明一下ovs的概念中 ‘桥’ 这个词的意思就是指交换机。我们说创建一个网桥，其实说的意思就是创建一个交换机。而端口则是指交换机的网口。
常用命令：
![image](https://github.com/lin546/sdn-project/assets/23090371/94482383-b3da-4561-969a-0a4c50f0c896)
2、ovs-ofctl

该工具是OpenFlow交换机的命令行管理工具，用于管理OVS作为OpenFlow交换机时的各种参数，用户可以通过ovs-ofctl查询或修改 OpenFlow 交换机的状态、配置和流表项等信息。ovs-ofctl命令格式为ovs-ofctl[命令][选项],常用命令见表：
![image](https://github.com/lin546/sdn-project/assets/23090371/48e0b608-ccb0-437c-9a95-69aef6ca7113)
说明：若需要设置允许的OpenFlow版本(默认为v1.0)可以使用选项-O或--protocols进行设置；若需要查看命令的帮助信息，可以使用选项-h或--help进行查看；若需要查看版本信息，可以使用选项-v或--version进行查看。

## 三、Docker 容器连接 OVS
本文假设已经安装了 Open vSwitch与Docker。

1、Install ovs-docker utility

正常情况下，安装OVS时默认会安装ovs-docker插件，如果没有安装的话，可以通过以下命令进行安装。

cd /usr/bin
wget https://raw.githubusercontent.com/openvswitch/ovs/master/utilities/ovs-docker
chmod a+rwx ovs-docker

2、Create an OVS bridge

Here we will be adding a new OVS bridge and configuring it, so that we can get the containers connected on the different network.

ovs-vsctl add-br ovs-br1
ifconfig ovs-br1 173.16.1.1 netmask 255.255.255.0 up

3、Add a port from OVS bridge to the Docker Container

● Creat two ubuntu Docker Containers

docker run -t -i --name container1 ubuntu /bin/bash
docker run -t -i --name container2 ubuntu /bin/bash

● Connect the container to OVS bridge

ovs-docker add-port ovs-br1 eth1 container1 --ipaddress=173.16.1.2/24
ovs-docker add-port ovs-br1 eth1 container2 --ipaddress=173.16.1.3/24

● Test the connection between two containers connected via OVS bridge using Ping command

4、Extra configuration

If the containers are required to be connected to internet then a port is required to be added to the ethernet bridge of host which can be configured as per the command mentioned below. Please add an extra bridge eth1 so that we dont affect the present state of the host.

ovs-vsctl add-port ovs-br1 eth1

参考

● [using-ovs-bridge-for-docker-networking](https://developer.ibm.com/recipes/tutorials/using-ovs-bridge-for-docker-networking/)