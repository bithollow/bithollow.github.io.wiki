# Universal sensing cap kit for IoT, Robotics development

- Background

  Introduction of IoT, Robotics ecosystem, drives, barrier, market, investment. Reported from BUSINESS INSIDER
  ![IoT](http://static-bii.businessinsider.com/image/5697ecbf771aeabc5e549175/infographic-%20the%20iot%202015_20150114.png%3C/p)

  Industry chain is gradually established, R&D institutions, companies, organizations are actively engaged in: raw materials, manufacturing, infrastructure, application development, etc.. In the development of fundamental devices and applications, in order to obtain the feedback from the environment, various types of sensors are playing an increasingly important role. In terms of a product in the early stage of development, how to choose proper prototyping board and the associated sensor board, determines the huge gap among the cost, development cycle and man power.

  The public development board build on top of various SoCs (System on Chip) produced by semiconductor companies, such as PandaBoard, BeagleBoard, Raspberry Pi, Arduino, etc., they are quite familiar to the first-line hardware and software R&D engineers. In the past few years, numerous successful electronic products are prototyping and validating on such public development board. Public development board gradually formed the scale of the market. Take Raspberry Pi series as example, they [officially announced](https://www.raspberrypi.org/blog/five-million-sold), int the past 3 years, up to the first quarter of 2015, over 5 million sets various models of the Raspberry Pi had been sold. Its customers are mainly students, various academic researchers, corporate pre-research departments, amateurs, etc., with these people, a worldwide technology community is established. Through variety of social channels, to exchange the experience of the their development, to show their achievements...rich functionality, reliable hardware, mature technology documentation and low price are all its irresistible appeal.

  - Problems encountered
    - IoT, Robotics

      When IoT, Robotics began to occupy public media, such typical development board can not satisfy the market needs gradually. Few of them equipped with sensors have been common in the mobile device components, like accelerometer, gyroscope, magnetometer, barometer, hygrometer, sonar, laser, computer vision, GNSS (Global Navigation Satellite System) and so on. Design house or R&D department purchasing separately and integrating them together, this increased the cost and complexity of development. Expand typical development board with a daughter board integrated sensors, improved the convenience of developing sensor-intensive hardware and software. However this kind of sensor board has huge gap compare to public development board market in volume. Various R&D projects in companies, use Raspberry Pi as a prototype example is gradually increasing, many projects need to obtain the attitude, location, or control PWM (Pulse Width Modulation) I/O even image acquisition for prototype mobile devices and wearable devices. Purchasing from different suppliers, usually cost more time, higher price. A few people noticed this, for instance the Raspberry Pi community designed [Sense HAT](https://www.raspberrypi.org/products/sense-hat/). This is a good start, people need more choices and a variety of different sensors integrated combination.

    - Transformation of autonomous machines

      Unmanned aircraft, autonomous vehicles like such depends on sensors and the corresponding algorithm to identify the environment, then automatically forming and reacting countermeasures. These kind of products filled with technology public media headlines. In the past many years, because the scenarios are relatively simple, these products are often used MCU (Micro Controller Unit) to perform relatively simple procedure, under minimal computing and storage resources. But now the scenarios become extremely complex, demand for complex control software, huge amount of data processing, distributed computing increased significantly. Ability of MCU becomes stretched, we want to use AP (Application Processor) to make up for the MCU's insufficiency, replace MCU by AP, increase the AP OS (Operating System) real-time response capability to take over bare-metal simple program or RTOS (Real Time Operation System). In an example of UAVs (Unmanned Aircraft Vehicles), many machine manufacturers have adopted Ardupilot navigation control software platform, originally run on the MCU + RTOS, but now gradually being ported to the AP + Linux. AP and Linux are the partner for majority of public development boards, on one hand, they have plenty of technical resources, on the other hand, neutralized the shortage of MCU capability. In the combination of AP + Linux, to provide integrated sensor suite is generating an increasing number of large-scale requirement.
      
  - Market survey

    Sony has rich product lines in civilian consumer electronic areas, with the popularity of DIY over the past decade, the concept of civilian consumer electronics is gradually extended from the end user product to the semi-finished modules which can be customized by individuals. Electronic building blocks, models and small computing platform, such kind of non-fixed-purpose products began to be the favorite flavor for DIYers of all ages, also, the topics of their leisure time. In Sony's product line, these products are relatively blank. Sophisticated semi-finished modules may become the next growth of individual consumer market.

    Sony can seize this burgeoning market, fully inspire and fulfill the curiosity of the participants, so that attract more and more people and make them love such semi-finished products which are easily customized; Using its unlimited passion for technology and services to deliver unique groundbreaking new exciting DIY experience; To create a market-leading semi-finished development board kits, sensor suites, common plug sockets, cables, radio kits, satellite positioning kits and so on, continuously building the distributed software platform, SDK, community, education and training services, thereby establishing a new era of DIY culture.

    We look forward to enter this window since 2013, in April 1, 2015, BitHollow team established. Its mission is to develop autonomous machines in the next 84 years, visioning to gradually replace various repetitive work of mankind with autonomous machines, to design and implement autonomous machine parts, core controller, control software, distributed computing sustaining platform. For IoT, Robotics and general electronic consumer market, first we start from the environment feedback which autonomous machine depends, expect to launch a control module integrated with sensors, the BH.

    In order to successfully push BH into the market, the team cooperates with open source community actively, implements HAL for popular software platforms such as ArduPilot, ROS; Design expansion ports meet the Raspberry Pi HAT standard, provides SPI, UART, I2C interfaces. Fully utilize the market size of these successful hardware and software platform, not only introduce BH as their accessory to exist customer base, but also make BH the touchstone for next generation of autonomous machine, gathering feedback and pursuing continuous evolution. Conservatively estimating, there are over 10 million BH suitable user worldwide, compare to population base, it is still a small minority, but for BitHollow, this is a start with infinite possibilities.

    BH module is designed to complement the public development board, adding movement attitude, environment data collecting, PWM I/O etc. With Raspberry Pi, Ardupilot together, to be the solution for unmanned aircraft controller; With any type of development board, one can make prototype for IoT devices, Robotics; In educational field, as a teaching sample, allow students to collect environment data via programming; It is also a good option for electronic model amateur and RC toy design houses.

- Specification
  - Hardware
    
    A PCB (Printed Circuit Board) with SMT (Surface Mount Technology), integrated accelerometer, gyroscope, magnetometer, barometer, GNSS, PWM I/O, RTC (Real Rime Clock), 64KB ROM, analog in, hardware extension ports SPI, I2C, UART, compatible with Raspberry Pi HAT standard, single or composite color LEDs controlled over GPIO.

  - Software
    
    Provide fully customized Raspberry Pi Real-time Linux Kernel, Rootfs for the above daughter board; Provide Ardupilot control software HAL (Hardware Abstract Layer) implementation (Also provide analog sonar HAL implementation out of the daughter board); Provide Ardupilot GCS (Ground Control Station) APMPlanner2 software support; Provide demo application, sample code to operate on sensors, documentation.

  - Coming next

    Implement Ardupilot HAL for optical flow sensor, computer vision image data collecting module, 2 DoF (Degree of Freedom) gimbal controller software, LTE (Long-Term Evolution) data link, etc..

- Application Scenario
  - Prototype development

    Complement kit for native public development board used in IoT, Robotics prototyping process, push from Sony internal gradually toward to the outside.

  - Education

    As educational assistant tool for computer science, automation, programming design. Allow students hands-on practice, design scenarios, assemble hardware, design control programs etc..

  - Hobby, toy

    DIY fix-wing plane, 3~8 multi-copter, rover, boat; Set way-points for the cruise path, satellite positioning, pilot status inquires from GCS; Provide optional solution for toy design houses.

  - Automatic control

    As components of field work robots, it can be used for EOD (Explosive Ordnance Disposal), forest fire, building facades inspection, power lines inspection.

- Customer groups
  - Developers, engineers
  - Students
  - DIY amateurs, toy design houses.

- Prototyping, validating solution

  In recent years, due to the outbreak of IoT concept based smart-health-sport products and individual consumer level UAV in the market, the price of the parts with positioning and attitude acquisition functions are gradually declining. Multi-sensors data fusion technology began to spread. Thus, we plan to select and integrate sensor parts available in the market which easily to be purchased, also these have good open source community support, in advance, combining with Raspberry Pi which has very active community, for our universal sensor cap development kit prototype solution.

- Development process

  To produce our universal sensor cap development kit v1.0, we need to go through the following phases:
  - Hardware prototype on breadboard

    In this phase, in order to quickly verify the feasibility of our idea, we are going to use a breadboard and existing sensor module in the market to build a quick evaluation prototype, as the reference of later PCB design.

  - Prototype software stack and integrating

    In this phase, we will select proper open source software stack according to the quick evaluation prototype hardware, enable the software stack on this prototype hardware. In our idea, after the comprehensive evaluation, we plan to choose Linux 4.x kernel, Preempt RT 4.x patch, Debian Jessie armv7a hf rootfs, Ardupilot 3.x as the prototype software stack.

  - Schematic and PCB layout

    In this phase, according to the validation result on the quick evaluation prototype in previous phase, we will design a cap compatible with Raspberry Pi HAT standard.

  - Engineering sample production and software optimization

    In this phase, we will produce small batch of engineering samples for trial, together with the selected prototype software stack of Raspberry Pi to do integrated verification, based on the verification result, optimize related hardware and software, so as to achieve the overall stability and functionalities.

  - Demo application development and demonstration

    In this phase, we will select a concrete and feasible use case scenario, apply our idea to it, if necessary, develop software module required by the scenario in advance. In our actual idea, we will choose UAV flight controlling system as use case scenario, due to such system requires data fusion from various sensors, it is quite suitable to validate our idea.

  - Contribute software developed to open source community

    In this phase, we will contribute our software improvement in previous phases back to open source community, so as to maintain a good interaction with open source community, for the purpose of spreading our work output to Raspberry Pi ecosystem in the future.

- Current core technology
  - Cooperate with Ardupilot open source community
    - Integrate sensor data fusion
    - Implement Linux HAL
    - Implement Linux sample driver and application as the base of encapsulating SDK

  - Improve the real-time response on AP + Linux compare to MCU + RTOS, extend and fully utilize computing resources

    In order to fulfill the real-time sensor data acquisition needs, we plan to adopt real-time Linux kernel. Considering the limited time to create demonstration system, we choose preempt rt kernel patch, it is easy to apply, also has good real-time performance. In future, considering the needs of hard real-time, we will introduce better real-time framework like Xenomai in advance.

- Future technology extension value and content

  On top of our universal sensor cap development kit, we can squeeze the AP computing power inside Raspberry Pi, through adding the types of external sensors, implement following extended technologies in several directions:
  - Integrate visioning navigation

    In this direction, we can integrate high quality Sony image sensor, together with optical flow sensor, sonar, develop vision-based obstacle avoidance algorithm, implement visual autonomous navigation.

  - Integrate A/V streaming

    In this direction, we can utilize LTE data link, implement ONVIF (Open Network Video Interface Forum) like protocol interfaces usually seeing in Sony's surveillance cameras, achieve to broadcast real-time A/V streams or online storing etc..

  - Wireless charging

    In this direction, design charger-base which meet the high power wireless changing standard (A4WP etc.), make it could be easily attached to existing infrastructures, such as changing pile build for electric cars, cellular phone base station etc.; Design software support for autonomous searching, changing, leaving the charger-base then back to original work. So as to resolve electric autonomous machines cannot function in long distance or refill its energy without human intervention. Provide wireless charging hardware and software solutions to related industries.

  - BVR (Beyond Visual Range) control

    In this direction, get rid of the dependencies of private-band radio transmitting and receiving devices, acquire autonomous machine status, execute control command over cellular phone base station. Control link, data link could dynamically switch among multiple base station cellular, so as to achieve the purpose of remote controlling. For instance, UAVs can abandon the traditional hand-held radio remote control or receiver, only through the network connected GCS, reach  any area that the base station signal covers.

- Objectives
  - Short-term objectives

    Relying on Raspberry Pi community, as an educational platform, join into "Sony ExploraScience" (use semi-finished module to explain mechanism behind attitude controlling).
    
    We raised this short-term objective mainly because of the company mission "inspires and fulfills your curiosity". Children are always the most curious people, through our programs and prototypes, we have the confidence to make children perceive and understand the principles behind things, motivate their interest in engineering. In the meantime, if we could have the opportunity to bring some young fans to the company, we are more than willing to do so.

  - Mid-term objectives

    Promoting to the company's internal development departments, sustaining prototyping and validating of various products (if possible).

    We raised this mid-term objective mainly because of the company values "discovering what our customers value, and delivering it to them with passion and a clear sense of purpose", we face customers inside the company, based on the problems we met in our duty work, we found some internal customers have such kind of needs. For the "One Sony", our understanding is still limited, but if we can satisfy some of these needs, we are happy to challenge.

- Resources estimation
  - Raspberry Pi HAT
    -  2 man / months
    -  3000RMB
      - PCB productiong * 3 pcs
      - SMT * 3 suites
      - Parts * 3 suites
  - Build an introductory website
    -  1 man / month
    -  1000RMB
      - Domain service * 3 years
  - Build demonstration prototypes (a quadcopter, a rover or a boat)
    -  2 man / months
    -  6000RMB
      - Raspberry Pi3 * 3 sets
      - quadcopter frame and power train * 1 set
      - a rover frame and power train * 1 set