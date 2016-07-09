# Universal sensing cap kit for IoT, Robotics development

- Background

  Introduction of IoT, Robotics ecosystem, drives, barrier, market, investment. Reported from BUSINESS INSIDER
  ![IoT](http://static-bii.businessinsider.com/image/5697ecbf771aeabc5e549175/infographic-%20the%20iot%202015_20150114.png%3C/p)

  Industry chain is gradually established, R&D institutions, companies, organizations are actively engaged in: raw materials, manufacturing, infrastructure, application development, etc.. In the development of fundamental devices and applications, in order to obtain the feedback from the environment, various types of sensors are playing an increasingly important role. In terms of a product in the early stage of development, how to choose proper prototyping board and the associated sensor board, determines the huge gap among the cost, development cycle and man hour.

  The public development board build on top of various SoCs produced by semiconductor companies, such as PandaBoard, BeagleBoard, Raspberry Pi, Arduino, etc., they are quite familiar to the first-line hardware and software R&D engineers. In the past few years, numerous successful electronic products are prototyping and validating on such public development board. Public development board gradually formed the scale of the market. Take Raspberry Pi series as example, they [officially announced](https://www.raspberrypi.org/blog/five-million-sold), int the past 3 years, up to the first quarter of 2015, over 5 million sets various models of the Raspberry Pi had been sold. Its customers are mainly students, various academic researchers, corporate pre-research department, amateurs, etc., with these people, a worldwide technology community is established. Through variety of social channels, to exchange the experience of the their development, to show their achievements...rich functionality, reliable hardware, mature technology documentation and low price are all its irresistible appeal.

  - Problems encountered
    - IoT、Robotics

      When IoT, Robotics began to occupy public media, such typical development board can not satisfy the market needs gradually. Few of them equipped with sensors have been common in the mobile device components, like accelerometer, gyroscope, magnetometer, barometer, hygrometer, sonar, laser, computer vision, GNSS and so on. Design house or R&D department purchasing separately and integrating them together, this increased the cost and complexity of development. Expand typical development board with a daughter board integrated sensors, improved the convenience of developing sensor-intensive hardware and software. However this kind of sensor board has huge gap compare to public development board market in volume. Various R&D projects in companies, use Raspberry Pi as a prototype example is gradually increasing, many projects need to obtain the attitude, location, or control PWM I/O even image acquisition for prototype mobile device and wearable device. Purchasing from different suppliers, usually cost more time, higher price. A few people noticed this, for instance the Raspberry Pi community designed [Sense HAT](https://www.raspberrypi.org/products/sense-hat/). This is a good start, people need more choices and a variety of different sensors integrated combination.

    - transformation of autonomous machines

      Unmanned aircraft, autonomous vehicles like such depends on sensors and the corresponding algorithm to identify the environment, then automatically forming and reacting countermeasures. These kind of products filled with technology public media headlines. In the past many years, because the scenarios are relatively simple, these products are often used MCU (Micro Controller Unit) to perform relatively simple procedure, under minimal computing and storage resources. But now the scenarios become extremely complex, demand for complex control software, huge amount of data processing, distributed computing increased significantly. Ability of MCU become stretched, we want to use AP (Application Processor) to make up for the MCU's insufficiency, replace MCU by AP, increase the AP OS (Operating System) real-time response capability to take over bare-metal simple program or RTOS (Real Time Operation System). In an example of UAVs (Unmanned Aircraft Vehicles), many machine manufacturers have adopted ardupilot navigation control software platform, originally run on the MCU + RTOS, but now gradually being ported to the AP + Linux. AP and Linux are the partner for majority of public development boards, on one hand, they have plenty of technical resources, on the other hand, neutralized the shortage of MCU capability. In the combination of AP + Linux, to provide integrated sensor suite is generating an increasing number of large-scale requirement.
      
  - 市场调研

    索尼在民用消费电子领域有丰富的产品线，而近十年来随着DIY深入人心，民用消费电子的概念正在逐渐从最终消费品延展到可以由个体消费者定制的半成品，甚至多目的、多用途的玩家电子。电子积木、模型、小型计算平台这样没有固定目的的产品开始受到各个年龄阶段消费者青睐，成为茶余饭后的话题。索尼的产品线中，这类产品相对空白，经过精良构思的半成品是否有可能成为推向个体消费市场的增长点，留给我们遐想的空间。

    索尼可以抓住这个正在萌芽的市场，充分激发和满足受众的好奇心，让越来越多的人关注并且喜爱可以自我定制的半成品产出；发挥其在技术和服务领域的无限激情，为消费者提供独有的、具有开创性的、激动人心的DIY体验；创造出领先市场的半成品开发板套件、传感器套件、通用插接口套件、连接线、无线电收发套件、卫星定位套件等，持续地为它们建立分布式软件平台、SDK、社区、教育培训服务，进而建立新的DIY纪元及文化。

    我们自2013年起期望进入这个窗口，于2015年4月1日成立BitHollow团队，把发展未来84年的自治机器作为使命，以使用自治机器逐步替代各种人类重复劳动作为愿景，设计和实现自治机器零部件、核心控制器、控制软件、分布式计算支撑平台。针对IoT、Robotics市场和普通民用消费电子市场，我们首先从自治机器依赖的环境反馈入手，预想推出一款集成传感器的控制模组BH。

    为了成功把BH推向市场，积极和开源社区合作，为流行的软件平台如ArduPilot、ROS提供BH模组HAL；为BH设计满足Raspberry Pi HAT标准的扩展接口，提供SPI、UART、I2C等扩展接口。充分利用这些成功软硬件平台的市场规模，既将BH作为兼容它们的衍生品推向其既存用户群，又将BH作为开创下一代自治机器的试金石充分搜集反馈和追求持续演进。保守估计全球范围BH适用用户群体在1000万人以上，相对于人口规模，仍然是小众的存在，不过对于BitHollow却是一个有无限可能的开始。

    BH模组旨在为公用开发板套件补全运动姿态、环境数据采集、输入输出控制等这些原本缺失的环节。配合Raspberry Pi、Ardupilot一起，可以作为无人机控制器解决方案；配合任何一种类型的开发板，可以制作IoT、Robotics产品原型；配合教育领域，可以作为教学样本，让学生编程采集环境数据；对电子电动模型业余爱好者、遥控玩具设计机构都是很好的选择方案。

- 方案定义
  - 硬件部分
    
    一块PCB经SMT贴片，集成加速度计、角速度计、磁场强度计、气压计、全球导航卫星系统（GNSS）、脉冲宽度调制（PWM）输入输出、实时时钟（RTC）、64KB外存（ROM）、模拟信号输入的女儿板，提供硬件扩展接口SPI、I2C、UART，兼容Raspberry Pi HAT标准，可通过GPIO控制单色、复合色LED若干。

  - 软件部分
    
    为上述女儿板提供完全定制的RaspberryPI Real time Linux kernel、rootfs；提供Ardupilot控制软件的硬件抽象层支持（上述女儿板所带传感器外加模拟超声波输入）；提供Ardupilot地面站（APM Planner 2）软件支持；提供演示应用程序、传感器操作示例代码、文档手册。

  - 下一步加入

    支持硬件光流传感器、机器视觉图像采集模组、二自由度云台控制和对应软件、TD-LTE数据连接等。

- 应用场景
  - 原型开发

    各种IoT、Robotics原型开发过程中对原生开发板的补足套件，从索尼内部逐渐推向外部。

  - 教育

    作为计算机科学、自动控制、程序设计教学工具。让学生动手实践，设计场景、组装硬件、设计控制程序。

  - 业余爱好、玩具

    DIY固定翼无人机、3～8旋翼无人机、无人车辆、无人船只，可从地面站规划自巡航路线、卫星定位、状态查询；为玩具设计厂提供方案。

  - 自动化控制

    作为野外无人作业机器人组件，可用于排爆、森林防火、建筑物外墙检测、高压线检查。

- 客户群体
  - 开发者、工程师
  - 学生
  - DIY爱好者、玩具设计厂

- 设计何种原型，验证方案

  近两年，基于IoT概念的智能健康运动产品和消费类无人机产品市场的爆发，带有定位，姿态获取功能的传感器元件价格逐年下降，多传感器的数据融合技术也逐渐开始普及，因此我们选取并集成了市面上容易采购到，且开源社区支持比较好的一些传感器元件，并结合目前社区非常活跃的Raspberry Pi作为我们通用传感器开发套件的原型论证方案。<此处添加示意图>

- 开发流程

  为了推出我们的通用传感器开发套件v1.0版本，我们需要经历下面几个工作阶段：
  - 面包板硬件原型搭建

    该阶段，为了快速验证创想的可行性，我们会用面包板和市面上能采购到的传感器模组来搭建硬件快速验证原型，为后续PCB设计提供参考。

  - 原型软件系统选取和整合

    该阶段，我们会根据搭建好的硬件快速验证原型选取合适的开源软件系统，使整合好的软件能够在硬件快速验证原型上正常运行起来。在我们的创想中，经综合评估，我们预计会选择Linux 4.x内核，Preempt RT 4.x实时内核Patch，Debian Jessie armv7a hf根文件系统，ArduPilot 3.x软件等为原型软件系统。

  - PCB原理图和Layout设计

    该阶段，我们会根据前期硬件快速验证原型的结果，来具体设计这块符合Raspberry Pi的HAT兼容标准的扩展板。

  - 小批量试制和软件优化

    该阶段，我们会小批量试制这块扩展板，结合Raspberry Pi对选定的原型软件系统进行联合调试，并根据调试的结果，对相关硬件和软件进行优化修改，以期达到扩展板在功能上的整体稳定和可用状态。

  - 演示应用开发和展示

    该阶段，我们会选定一个具体可行的应用场景，将我们的创想应用到该场景，并根据需要扩展开发使用场景所需要的软件系统。在我们的实际创想中，我们将会选取无人机飞控系统作为应用场景，因为飞控系统涉及到多种传感器的数据融合，非常适合全面验证我们的创想。

  - 软件反馈开源社区

    该阶段，我们会将前期积累的软件改进回馈给开源社区，以期和开源社区保持良好的互动，便于将我们的工作成果推广到Raspberry Pi的生态系统中去。

- 目前技术核心
  - 与ardupilot开源社区合作
    - 集成传感数据融合

    - 实现Linux HAL

    - 实现Linux示例驱动和应用代码，为封装SDK做基础

  - 改善AP上Linux相对MCU上RTOS的实时性，扩展并充分利用计算资源

    为了满足传感器数据采集的实时性需要，我们采用实时Linux内核，考虑到制作演示系统的时间限制，我们使用Real time kernel patch这种最容易实现并且实时性比较好的方式。今后，考虑到硬实时性的需要，还会进一步整合Xenomai等比较完善的实时框架。

- 将来技术延展价值和内容

  在当前我们通用传感器开发套件方案的基础上，还可以进一步挖掘Raspberry Pi的AP运算潜力，并通过扩展外置传感器种类，实现下面几个方向的技术延伸：
  - 集成视觉导航

    该方向上，可以集成索尼高品质的图像传感器，并融合光流传感器，超声波距离传感器的传感数据，开发基于视觉景深的壁障算法，实现视觉自主导航。

  - 集成av streaming

    该方向上，可以集成LTE网络数传功能，结合索尼监控安防相机中常用的ONVIF等协议，实现视频流的实时转播和在线存储等功能。

  - 无线充电

    该方向上，设计符合无线大功率充电标准（A4WP等）的充电基座，使其可以依附于已有基础设施，如电动车企业建立的充电桩、通讯网络基站等；设计自治式找寻、自充、自动驶离充电站继续作业的软件支撑。旨在解决电驱动自治机器不能长距离无人作业、补充能量，向相关行业提供无线充电软硬件解决方案。<添加充电基座依附于基础设施为自治机器充电示意图>

  - 超视距控制

    该方向上，摆脱使用私有频段无线电发射接收装置，通过通讯网络基站获得自治机器状态、实施控制。控制链、数据链可以在多基站小区内动态切换，而达到远距离控制目的。例如，无人飞机可以不再使用手持传统无线电遥控器、接收机，仅仅通过连入互联网络的地面站控制，到达任何基站信号覆盖的地区。<添加基站和自治机器互联示意图>

- 短期目标、中期目标
  - 短期目标

    依托于Raspberry Pi社区，作为教育平台，进入索尼探梦展示区（用半成品解释姿态控制背后的工作原理，如果可能的话）
    
    提出这个短期目标，主要是基于”激发和满足好奇心”这个公司使命，小孩子始终是最具有好奇心的人群，通过我们的方案和原型，有信心让小孩子感知并理解事物背后的原理，激发他们对于工程学的兴趣。同时，如果能够有幸给公司带来一些年轻的追捧者，将会非常乐意去尝试。

  - 中期目标

    推广到公司内部有需要的开发部门，支持各种产品原型验证及开发（如果可能的话）

    提出这个中期目标，主要为了体现”洞悉何为我们的顾客所珍视，并以充沛的激情和清晰的目标为他们提供所需”这个价值观，我们面对的客户都是来自公司内部，基于实际从事的工作中所碰到的问题，发现内部客户有这样的需求，对于整个大公司来说，目前的认知非常有限，
但如果能够通过这个创想切实解决一些内部客户的需求，将乐于去挑战。

- 投入估算
  - 做一个Raspberry Pi的HAT板
    -  2人月
    -  3000RMB
      - PCB制板 x 3套
      - SMT贴片 x 3套
      - 元器件 x 3套
  - 做一个介绍性的网站
    -  1人月
    -  1000RMB
      - 域名服务费 x 3年
  - 做模型控制的演示（一架无人模型飞机、一辆无人模型小车、一艘无人模型船只）
    -  2人月
    -  6000RMB
      - Raspberry Pi3 x 3套
      - 模型飞机机架及动力总成 x 1套
      - 模型小车机架及动力总成 x 1套 

### ETA
- 6/M完成细节内容和部分插图，6/E完成完整演示用PPT
- 直接在本页编辑加入内容细节，实在太多的部分做成公开gist，从这里链接过去