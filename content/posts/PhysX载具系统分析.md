---
title: PhysX载具系统分析
date: 2026-12-06T15:50:47+08:00
tags:
  - 游戏开发
  - 物理引擎
categories:
  - game development
series:
  - 从0开始制作游戏物理引擎
series_order: 20
draft: true
---

[PhysX载具官方文档](https://nvidiagameworks.github.io/PhysX/3.4/PhysXGuide/Manual/Vehicles.html)

车辆动力学(Vehicle Dynamics)是有专门的理论的，[推荐课程](https://www.youtube.com/watch?v=powT52Isd-Q&list=PLEzzQIuBvBkoqJOP2IL3Elt6Ra8j4zFL3)

# 现实中的载具理论

## 理论

很多计算和公式都是从现实中车辆理论中得来的，所以首先要了解现实中车辆的组成部分和理论：

[汽车组成视频](https://www.bilibili.com/video/BV1tbtMePEeh/?share_source=copy_web&vd_source=e1b8baee842192a0e6b2b7d9ef8e10ef)

![汽车构造图](/static/assets/PhysX载具物理分析/汽车构造图.png)

![汽车变速器示意图](/static/assets/PhysX载具物理分析/汽车变速器示意图.png)

![汽车悬挂示意图](/static/assets/PhysX载具物理分析/汽车悬挂示意图.png)

汽车主要组成有：

- 发动机(Engine)：提供动力输入。（[原理](https://www.youtube.com/watch?v=ZQvfHyfgBtA)视频）
- 变速齿轮(Gear)：即档位。换挡时是通过切换不同大小和齿轮数的变速齿轮来切换发动机传输给传动轴的功率的。一端连接在离合上（自动挡连接在自动变速箱上），另一端连接在传动轴上。
    - 传动比的定义是：主动齿轮齿数/从动齿轮齿数。传动比越大，主动轮跑一圈，从动轮跑的圈数越大。即传动比越大，发动机给车轮的功率越大。
    - 档位越高传动比应当越低。
- 传动轴：一端连接在发动机，另一端连接在差速器上，将发动机的力传导给车轮从而驱动车子前进。
- 离合器(Clutch)：手动挡车中，介于变速齿轮和发动机之间，用于阻断变速齿轮+传动轴和发动机的连接。当踩下离合踏板时，离合器会连带变速齿轮从发动机上离开。此时才能调整变速齿轮进行换档。（[原理](https://www.bilibili.com/video/BV1vP4y1x7U9/?share_source=copy_web&vd_source=e1b8baee842192a0e6b2b7d9ef8e10ef)视频）
- 自动变速箱(Autobox)：自动挡车中用来替代离合器+变速齿轮的结构。可以根据车速自动变换档位。
- 差速器(Differential)：用于决定如何将传动轴传来的力分配给驱动轮。差速器决定了车子有多少个驱动轮（驱动轮会接受发动机的力）。差速器主要是让驱动轮有不同的运动速度。因为车子转向时内侧车轮速度理应较低而外侧则较高，如果两侧车轮转速一样则很难转向甚至会导致翻车。（[原理](https://www.bilibili.com/video/BV1Cx411H7YH/?spm_id_from=888.80997.embed_other.whitelist&t=18.288602&bvid=BV1Cx411H7YH&vd_source=cb60c670b9b482f512a7f10d235b9b30)视频）（[差速器作用](https://www.zhihu.com/tardis/zm/art/552258687?source_id=1005)文章）
- 车底盘：连接车轮，悬挂和承载车身的部件。
- 悬挂(Suspension)：由弹簧、减震筒和连杆所构成，将车轮连接到底盘的装置

	![汽车悬挂剖面图](/static/assets/PhysX载具物理分析/汽车悬挂示意图2.png)

- 车轮(Wheel)：
    - 轮胎(Tire)
    - 轮毂：去除轮胎的部分
- 防倾杆(Anti-Roll Bar(ARB))：在车前方连接车前轮的悬挂，防止车辆倾斜的杆子。（[原理](https://zh.wikipedia.org/zh-cn/%E9%98%B2%E5%82%BE%E6%A1%BF)）
- 控制相关：
    - 油门(Acceleration)：增大发动机功率
    - 脚刹(Brake)：将刹车片和车轮贴紧，通过很强的摩擦力阻止车轮运动从而实现刹车（注：和发动机无关）
    - 手刹(HandBrake)（也叫驻车制动器）：([手刹与脚刹的原理和区别](https://www.youtube.com/watch?v=h6ej2BoAmvA)视频）：一种更强力的停止车轮运动的方式。提供的摩擦力更快更大（有些是藏在轮毂里通过机械控制直接停止轮毂旋转。有些是通过将两侧刹车片夹紧车轮通过摩擦力迫使车轮停止）
    - 换挡器(GearUp/GearDown)
    - 转向(Steer)：控制车轮转向

还有一些纯理论需要了解：

- 轮胎的角度：轮胎有三种角度
    - 转向角(Steer Angle）：就是轮胎转向时的角度
    - 外倾角(Camber Angle)：车辆静止状态下，从前往后看，车轮与竖直方向的夹角
    - 束角(Toe Angle)：车辆静止状态下，从上往下看，车轮与前方向的夹角
    - 建议看[这篇文章](https://zhuanlan.zhihu.com/p/99959697)以更好了解
- 阿克曼转向（只影响车轮朝向，不怎么影响车速，这里不做详细介绍）：是在转向时通过调整车辆的转向角，从而尽量让车轮前进时做纯滚动运动，以减少滑动摩擦的技术。（[原理](https://blog.csdn.net/interestingi/article/details/132142545)文章）
- 轮胎打滑：当车轮转速>车子前进速度时说明轮胎开始打滑。设机轮接地点A相对于地面的线速度为 $V_a$ ，轴心速度为 $V_x$ ，打滑率为 $\frac{V_a}{V_x }$ 。纯滚动的时候， $V_a = 0$ ，即打滑率为0。车轮刹死的时候，打滑率为100%。

## 一些特定现象解释

### 为什么上坡时要降低档位

首先，传动比越低，发动机传给载具的动力越大。而档位越低传动比越低。汽车上坡的时候显然需要更大的扭矩，所以要降低档位。

### 为什么档位越高传动比反而越高，为了维持速度不应该降低传动比增大力矩吗

因为有惯性。汽车达到指定速度后由于惯性只需要给更少的力就可以维持/继续增大速度了。所以在高速行驶时，档位越高传动比反而应该降低。

### 什么是熄火

熄火是指发动机停转的情况。

常见的熄火情况如下：

- 发动机被车轮带停：当不踩离合时，发动机和车轮通过传动轴连接，车轮如果停了就会给发动机带停：
    - 突然踩刹车急停。此时轮子停转带动发动机停转。正确做法是先踩刹车把车速(发动机转速)降下来，然后踩离合再踩刹车。这样可以让车轮停转但是发动机仍旧转动。
    - 起步时，挂一档后松开离合太快，此时发动机输出的力可能克服不了起步的摩擦力，车轮不转，发动机也会被车轮带停

### 发动机既然需要油才能运转，那是如何启动的，启动时就给油了吗

是也不是。

现代大多数车启动时，是通过连在发动机上的电动马达带动发动机，是靠电不是靠油。但之后汽车控制系统也会自动喷油来加速启动。

### 为什么有些时候车启动不了，但是下车推车后踩油门车就可以正常跑了

可能是电机坏了，启动不了发动机。此时不踩离合的情况下，发动机通过离合，传动轴和车轮连接。此时下车推车车轮会带动发动机旋转，相当于变相启动发动机。

### 什么是空档滑行

空档就是发动机不和传动齿轮连接的档位。此时发动机的力不会传给车轮。此时汽车完全靠本身的惯性行驶。

# PhysX中的载具动力学

PhysX的载具计算中，会计算各个部件给予车体的力，最后将力附加给载具的物理刚体。至于最后的速度和位置则交给物理引擎底层进行模拟。

按代码顺序的话，是先计算轮胎和悬挂对车体产生的力，再计算发动机传给轮胎的速度。但是现实中是发动机先影响轮胎速度，然后轮胎通过与地面的摩擦产生前进的力。

## 车身

![PhysX汽车](/static/assets/PhysX载具物理分析/PhysX汽车.png)

PhysX的车只有一个刚体（PhysicsActor），此刚体上只包含：

- 车身(Chassis)的PhysicsShape：参与物理模拟
- 轮子(Wheel)的PhysicsShape：不参与模拟，只使用Raycast/Sweep查询撞到的物体

刚体的位置为`Actor Center`。载具配置中的`Center Of Mass`是相对于`Actor Center`的偏移量，用于定义整辆车（车身+车轮+悬挂等）的质心位置。

而每个车轮的位置则是相对于质心的位置。

## 轮胎和悬挂

每个车轮都有一条悬挂连接在底盘上（PhysX中没有底盘概念，是连接在车身上）。

悬挂相关参数：

- 悬挂弹簧相关：
    - ![PhysX悬挂](/static/assets/PhysX载具物理分析/PhysX悬挂.png)
        
    - 强度（`SpringStrength`）$\in [0, +\infty), kg/s^2$，用于胡克定律 $f = -kx$ 中的 $k$
    - 阻尼率(`SpringDamperRate`) $\in [0, +\infty), kg/s$：弹簧相关的阻尼
    - 最大压缩长度(`MaxCompression`) $\in [0, +\infty),m$
    - 最大拉伸长度(`MaxDroop`) $\in [0, +\infty),m$
    - 悬挂弹簧支撑的车辆质量(`SprungMass`) $\in [0, +\infty),kg$
- 车轮角度相关：
    - 外倾角 $\in [-\frac{\pi}{2}, \frac{\pi}{2}]$：从车辆前方观看轮胎的角度，负外倾角能够产生更大的过弯侧向力，提高抓地性能
        - 悬挂弹簧静置时:`CamberAtRest`
        - 悬挂弹簧在满压缩时的: `CamberAtMaxCompression`
        - 悬挂弹簧在满拉伸时：`CamberAtMaxDroop`

车轮相关参数：

- 车轮位置参数：车轮必须是圆柱形，所以有圆柱半径，圆柱高度和车轮位置三个参数
- 质量(`mass`) $\in [0, +\infty), kg$
- 转动惯量(MOI) $\in [0, +\infty), kg\cdot m^2$：转动惯量是物理学中的概念，可认为是转动时的质量，越大越不容易转动，同时也越不容易停下来。
- 阻尼率(`damping_rate`) $\in [0, +\infty), kg\cdot m^2/s$：车轮的阻尼
- 最大脚刹力矩(`max_brake_torque`) $\in [0, +\infty), kg \cdot m^2 / s^2$：力矩是施加给旋转的力。力矩越大刹车越快
- 最大手刹力矩(`max_handbrake_torque`) $\in [0, +\infty), kg \cdot m^2 / s^2$
- 最大转向角(`max_steer`) $\in [0, +\infty), rad$：轮胎最大能转多少角度
- 束脚(`toe_angle`) $\in [0, \frac{\pi}{2}]$（坦克不使用）：从车辆顶部往下看车轮的角度。实际生活中是因为外倾角会导致轮胎一侧更容易磨平，所以使用束角让轮胎的磨损变得更均匀。实际PhysX计算中只是影响轮胎位置不影响力。

![汽车前束角](/static/assets/PhysX载具物理分析/汽车前束角.png)

车胎相关参数

- 刚度：
    
    - ![img](/static/assets/PhysX载具物理分析/汽车刚度.png)
    - 显然，越硬的刚度，接触到物体时传递给车身的力更大。
    - 横向刚度(`lateral_stiffness_x`, `lateral_stiffness_y`) \in [0, +\infty)
        - 此值影响车辆侧向滑移的力。比如转向时，在左右存在高度差的斜坡上行驶时的力。值越大力越大。
        - 轮胎横向刚度是轮胎载荷的描述，在零载荷附近具有线性行为，在大载荷下趋于平缓（因为此时轮胎被压扁了更难以产生形变，刚度几乎确定）。
        - 横向是指朝向轮胎外/内侧:
        - 最小归一化负载 $\frac{min\_load}{static\_load}$ 为车体最小负载（比如车子轮胎几乎离地时）除以车体静止时负载，`lateral_stiffness_x`描述了在此时的轮胎刚度（即最小刚度）。
        - `lateral_stiffness_y`则描述了当几乎满负载时的轮胎最大刚度。
        - 最后的横向力使用刚度和滑移率的乘积表示：
        - $f_{lateral} = Stiffness_{lateral} \cdot Slip_{lateral}$
    - 纵向刚度(`longitudinal_stiffness`) $\in [0, +\infty)$。这里是单位重力加速度下轮胎纵向刚度。
	    - 纵向刚度影响轮胎前进时的力，值越大力越大。
	    纵向指轮胎前进&滚动的方向。
	* 轮胎整体的纵向刚度计算为：stiffness = $g \cdot LongitudinalStiffness$（$g$为重力加速度）
    - 而对应的纵向的力可以计算为：$f = g \cdot LongitudinalStifness \cdot LongitudinalSlip$
    - $LongitudinalSlip$是纵向滑移率
    - 外倾角刚度(CamberStiffnessPerUnitGravity) $\in [0, +\infty)$：当车的负载更高时外倾角会被挤压变得更大。
	    - 外倾角固定时，值越大给出的力越大，计算公式为：
        $f = g \cdot CamberStiffnessPerUnitGracity \cdot CamberAngle$
        
- 摩擦和滑移率的关系图(`friction_vs_slip_graph`)：由三个点构成，每个点的x是摩擦因子，y是纵向滑移率，这三个点构成一个图表：
    

TODO：图表

P1.x必须是0表示轮胎纵向不打滑，P1.y表示轮胎纵向不打滑时的摩擦力

P2.y是轮胎可能达到的最大摩擦力，P2.x则是在此摩擦力下的滑移率

滑移率超过P2.x后，根据物理，摩擦力可能反而会下降至P3.x。

如果滑移率超过P3.x，后续的所有摩擦力都是P3.y。

### 对载具的影响

#### 计算悬挂力

在每帧的开始，会通过轮子接触到的物体计算悬挂弹簧的长度。因为轮子踩到的位置是通过射线检测得到的，所以可以得到射线发射起点到击中物体的距离。然后将弹簧静置长度(轮胎直径+弹簧最大压缩长度)与此距离相减得到变化长度 jounce。如果为正代表弹簧压缩，否则是拉伸。

$$
jounce = D_{max\_compression} + R_{wheel} * 2.0 - D_{raycast}
$$

接下来将重力沿着悬挂方向分解，得到平行和垂直于悬挂的分量：

$$
\vec{gravity} = \alpha \vec{\omega} + \beta \vec{T}
$$

其中 $\vec{\omega}$ 是平行向量 $\vec{T}$ 是垂直向量

然后计算压缩速度：

$$
jounce\_speed = \frac{jounce_i - jounce_{i - 1}}{dt}
$$

然后根据胡克定律计算沿着悬挂方向的弹簧力：

$$
f_{spring} = (jounce + max\_droop) \cdot spring\_strength
$$

然后计算沿着悬挂方向的悬挂力标量：

$$
f_{parallel} = M_{sprung} \cdot \alpha \cdot jounce\_speed \cdot spring\_damper\_rate + f_{spring}
$$

接着计算垂直于悬挂方向的悬挂力标量：

$$
f_{perpendicular} = M_{sprung} \cdot \beta
$$

将两力合成即可得到某个悬挂的最终力

$$
f_{susp} = f_{parallel}\vec{\omega} + f_{perpendicular}\vec{T}
$$

如果此时轮胎接触到了动态物，会更新悬挂力：

$$
f_{susp} = \min{(\frac{||f_{susp}||}{M_{hit\_actor}}, acceleration_{hit\_actor})} \cdot M_{hit\_actor}
$$

#### 计算轮胎负载

PhysX将悬挂力作为轮胎负载：

$$
tire\_load = f_{susp}
$$

但是不能直接使用此负载。因为可能导致两帧时间间隔较大时，悬架弹簧的运动幅度远大于生活中的幅度。在崎岖不平的表面上可能会将汽车抬起更高。所以PhysX还做了一个过滤器让他平滑一些。

#### 计算轮胎滑移率

![汽车滑移率](/static/assets/PhysX载具物理分析/汽车滑移率.png)

滑移率的公式是轮胎线速度除以车体速度

$$
slip = \frac{V_{wheel}}{V}
$$

横向滑移率计算直接套用公式：

$$
Slip_{lateral} = atan{ \frac{V_{lateral}}{V_{car}}}
$$

纵向滑移率要分情况讨论：

- 非坦克
$$
Slip_{longitudinal} = \frac{V_{longitudinal} - V_{car}}{\max{(|V_{wheel}|， |V_{car}|)}}
$$

- 坦克
$$
Slip_{longitudinal} = \frac{V_{longitudinal} - V_{car}}{|V_{car}|}
$$

#### 计算Camber倾角

$$
camber = \begin{cases} CamberAtRest + jounce \frac{CamberAtMaxCompression}{MaxCompression} & jounce > 0 \\ CamberAtRest -jounce \frac{CamberAtMaxDroop}{MaxDroop} & jounce \le 0 \end{cases}
$$

也就是做一个线性映射

#### 计算轮胎摩擦力

首先从 **摩擦和滑移率的关系图(****`friction_vs_slip_graph`) 中得到当前的摩擦因子，然后乘上用户定义的常量，记为$\mu$。

同时要求轮胎负载和用户设置的摩擦常量乘积大于0:（否则判定轮胎在空中）：

$$
tire\_load \cdot \mu_{multiplier} > 0
$$

然后就可以用此摩擦因素计算摩擦力。

#### 整合力

将上述各个力相加即是传给载具刚体的最终力。至于刚体接收力之后该如何运动，是底层物理模拟的事情。

## 发动机，离合，差速器和传动齿轮

发动机参数解释：

- 最大转速(`max_omega` $\in [0, +\infty)$)：给油门的时候会增大发动机转速。不踩油门会逐渐降低转速
    
- 转动惯量(`moment_of_inertia` $\in R$，单位是 $kg/m^2$，记为 MOI )：发动机的转动惯量。对应现实中的发动机中所有旋转部件的转动惯量综合（曲轴，活塞等旋转的转动惯量）
    
- 最大扭矩(`max_torque` $\in [0, +\infty)$)：当油门踩到底时，发动机允许的最大扭矩
    
- 气节门阻尼率(`damping_rate_0_throttle_clutch_disengaged/engaged`，`damping_rate_full_throttle` $\in [0, +\infty)$。前两个分别是离合开启和未开启时的阻尼率。最后一个是气节门最大阻尼率（当油门踩满时）。主要描述发动机上的进气门（气节门）的阻尼。阻尼越大进气越少，发动机燃油效率越低，发动机转速就越慢。
    
- 扭矩比率曲线(`torque_curve`)：引擎转速-引擎扭矩 的曲线图。x轴为引擎当前转速比上最大转速 $\frac{\omega}{\omega_{max}} \in [0, 1]$ 。y轴为当前扭矩比上峰值扭矩 $\frac{T}{T_{max}} \in [0, 1]$。可通过此曲线和当前引擎转速获得当前引擎扭矩
    

离合参数解释：

- `strength`（记为 K）：强度。指关上离合时发动机能够多快将速度传导给离合（因为离合的原理是使用可产生强大摩擦力的贴面贴着发动机转轴，从而让发动机带动离合再带动传动轴。这里的强度就是指摩擦强度，但不是真正的摩擦力，只是一个无量纲抽象数字）。值越大发动机给差分器的力越大
    

传动齿轮：

传动齿轮的原理是通过齿轮比进行发动机的功率转换。所以每个档位的齿轮有自己的传动比 `gear_ratio`。

除此之外还有切档的时间`switch_time`和一个影响所有传动比的`final_ratio`（只是为了更方便地一次性更改所有传动比）。

差速器（Differential）：

存储着不同轮子分到引擎力的比率（全部 $\in [0, 1]$）：

- 前后分离比率 FrontRearSplit    
- 左前轮和右前轮的分离比率 FrontLeftRightSplit    
- 左后轮和右后轮的分离比率 RearLeftRightSplit    

以及偏差值（ $\in [1, +\infty)$）：

- 前轮平均转速与后轮平均转速的最大允许比例 CenterBias ：当偏差超过时，差速器将把更多的扭矩转移到较慢的车轮上。
- 最大允许的左前轮和右前轮平均转速的最大允许比例 FrontBias：当偏差超过时，差速器将把更多的扭矩转移到较慢的车轮上。
- 最大允许的左后轮和右后轮转速比 RearBias：当偏差超过时，差速器将把更多的扭矩转移到较慢的车轮上。

注：差速器只影响驱动轮。

差速器通过一个公式 $SplitTorque(\omega_1, \omega_2) \rightarrow T_1, T_2$ 来计算两边的力矩比率。其中 $\omega_i$ 是车轮转速。

首先计算前后轮转速和：

$$
\omega_{front} = \omega_{front\_left} + \omega_{front\_right} \\ \omega_{rear} = \omega_{rear\_left} + \omega_{rear\_right}
$$

然后通过 Bias和 Split来计算两边的力矩比率：

$$
\begin{aligned}
\omega_{max} &= \max{(|\omega_1|, |\omega_2|)} \\
\omega_{min} &= \min{(|\omega_1|, |\omega_2|)} \\
\delta &= \omega_{max} - Bias \cdot \omega_{min} \\
\delta_{torque} &= \begin{cases} 0, & \delta \lt 0 \\ \frac{\delta}{\omega_{max}}, & otherwise \end{cases} \\
f_1 &= \begin{cases} Split (1 + \delta_{torque}), & |\omega_1| - |\omega_2| \lt 0 \\ Split (1 - \delta_{torque}), & otherwise \end{cases} \\
f_2 &= \begin{cases} (1 - \delta_{torque})(1 - Split), & |\omega_1| - |\omega_2| \lt 0 \\
(1 + \delta_{torque})(1 - Split), & otherwise \end{cases} \\
denom &= \frac{1}{f_1 + f_2}
\end{aligned}
$$

最后的力矩为：

$$
T_1 = f_1 \cdot denom \\ T_2 = f_2 \cdot denom
$$

然后就可以使用此公式计算各个轮子的力矩（以四驱车为例）：

$$
\begin{aligned}
TR_{front}, TR_{rear} &= SplitTorque(\omega_{front}, \omega_{rear}, CenterBias, FrontRearSplit) \\
TR_{front\_left}, TR_{front\_right} &= SplitTorque(\omega_{front\_left}, \omega_{front\_right}, FrontBias, FrontLeftRightSplit) \cdot TR_{front} \\
TR_{rear\_left}, TR_{rear\_right} &= SplitTorque(\omega_{rear\_left}, \omega_{rear\_right}, FrontBias, FrontLeftRightSplit) \cdot TR_{rear} \\
\end{aligned}
$$

### 对载具的影响

首先要计算引擎当前的扭矩：

$$
T_{eng} = accel \cdot T_{peak} \cdot T_{curve}(\frac{\omega_{eng}}{\omega_{eng\_max}})
$$

这里 accel是油门程度（和用户输入相关）， $T_{peak}$是引擎峰值扭矩， $T_{curve}(t)$则是获得扭矩比率的函数

然后得到引擎的阻尼率 $damp\_rate_{eng}$：

TODO:

就是判断一下离合是否踩下选择对应的用户设置的阻尼率。

然后根据手刹和脚刹判断一下当前刹车产生的扭矩：

$$

T_{brake} = -(brake \cdot T_{max\_brake\_torque\_i} + handbrake \cdot T_{max\_hand\_brake\_i}) |\omega_i|
$$

其中 $T_{max\_brake\_torque}, T_{max\_hand\_brake\_i}$ 和用户输入相关，是刹车和手刹的力矩设置。

接下来计算每个轮子的平均速度贡献 $AveContribution_i$，使用差速器提供的分离比率（以四轮为例）：

$$
\begin{aligned}
AveContribution_{front\_left} &= FrontRearSplit \cdot FrontLeftRightSplit \\ AveContribution_{front\_right} &= FrontRearSplit \cdot (1-FrontLeftRightSplit) \\ AveContribution_{rear\_left} &= (1-FrontRearSplit) \cdot RearLeftRightSplit \\ AveContribution_{rear\_right} &= (1-FrontRearSplit) \cdot (1-RearLeftRightSplit) \\
\end{aligned}
$$

接下来可以进行当前轮子和引擎的扭矩计算：

首先计算离合处的扭矩：

$$
T_c = K\cdot (G \sum{AveContribution_i \cdot \omega_i} - \omega_{eng} )
$$

其中

$$
G = gear\_ratio \cdot final\_ratio
$$

$\omega_i$ 是某个轮子的角速度。而  $\omega_{eng}$ 则是引擎转速

然后计算附加给车轮的力矩：

$$
T_i = G\cdot TR_i \cdot T_c + T_{brake\_i} + T_{tire\_i}
$$

同理，可以得到附加给发动机的力矩：

$$
T_{eng} = -T_c + T_{eng\_drive}
$$

其中 $T_{eng\_drive}$ 是发动机驱动的力矩。

根据扭矩公式，得到附加给车轮的角加速度：

$$
a_i = \frac{T_i }{MOI_i}
$$

其中 $MOI_i$ 是第i轮的转动惯量。

然后通过角加速度公式：

$$
a_t =\frac{\omega_{t + dt} - \omega_{t}}{dt} \Rightarrow \omega_{t + dt} - \omega_t = a_t dt = \frac{T_{t +dt}}{MOI_{t + dt}} dt \Rightarrow \omega_t = \omega_{t +dt} - \frac{T_{t +dt}}{MOI_{t + dt}} dt \tag{1}
$$

这里要考虑到阻尼率，所以有

$$
\omega_t = \omega_{t +dt} - \frac{T_{t +dt}}{MOI_{t + dt}} dt - damping\_rate_i \tag{2}
$$

同理，对引擎也可以得到一样的式子：

$$
\omega_{eng} = \omega_{eng + dt} + \frac{T_{eng}}{MOI_{eng}} - damping\_rate_{eng} \tag{3}
$$

联立2,3式。显然，这是一个i+1元方程组（i个轮子，1个引擎）。可以联立求解得到所有的 $\omega_{t +dt}, \omega_{eng+dt}$，即当前车轮的角速度和引擎转速。

## 用户输入

油门力度 & 刹车力度 & 转向大小等都是由用户输入决定的。

有两种用户输入，分别对应两种输入设备：

- 离散输入：只有输入和未输入两种状态，比如踩下油门，没踩油门。一旦输入总是最大功率（最大油门，最大转向角等）。用于键盘等使用按键的玩家
- 连续输入：值一般在$[0, 1]$之间，可以以一定的程度输入。适用于摇杆（比如转向时可以只转一点点角度）和方向盘等玩外设的玩家

目前小车是离散输入，坦克是连续输入。应该是之前封装有问题。以后可以把输入方式暴露给策划进行配置。

## 总结

整个过程可以分为两步，两者互相影响：

- 发动机，离合，差速器和传动齿轮：发动机提供车本身的动力，但是也会受到车轮带来的反向扭矩影响。发动机是改变车轮转速，并不直接改变车的速度
- 悬挂和车轮：车轮通过本身的速度，滑移率，摩擦力等，最后计算出对车子的力，进而影响车子的速度

## 调优指南

以下调优指南中的参数优先级按顺序排列

### 调整车的速度

- 用户的油门输入：显然，想要让车开的更快得给更足的油门
- 汽车质量 & 悬挂质量：发动机功率相同时，显然质量越轻跑的越快
- 引擎最大转速 & 最大扭矩， 以及 转速-扭矩 曲线图：可以通过调整这三者（比如在曲线图中拉高扭矩）来让引擎的扭矩提升
- 引擎阻尼率：减少阻尼率可以增大引擎功效
- 传动齿轮的齿轮比：传动齿轮决定着引擎最后能传给车轮多大的力矩
- 离合强度：强度越大，离合和发动机耦合的越紧，发动机的力损失越小
- 纵向刚度：提高刚度可以提高轮胎给车的力
    - 纵向刚度过低会导致轮胎滑移率过大，导致发动机提供的功率无法全部传递到车轮上
    - 纵向刚度过大会提升载具行驶时受到的阻力
- 滑移率-摩擦力图：通过减少滑移率/增大摩擦力来减少车轮打滑
- 表面-摩擦力图：通过调整不同表面的摩擦力来调整车速
- 其他组件的阻尼率：可以尝试调整，不过影响不大

### 调整车辆稳定性

#### 如果车辆在通过崎岖地形/转弯后不停晃动

- 增加悬挂的阻尼率

### 调整车的灵活性（转向速度）

- 用户的转向输入：要想转得快，方向盘得打的快
- 车轮最大转向角：调整车能够转向的最大角度
- 车身的转动惯量：转动惯量越小车越容易转动
- 横向刚度：横向刚度越大转向时朝外的离心力越大，可以适当减少来减少车的转向半径

### 调整车辆滑移

- 优先考虑悬挂质量是否过大。所有轮子的悬挂总和应该要和车身质量差不多
- 考虑悬挂弹簧的强度。强度过大可能导致抖动。但是这个影响很小很小。
- 如果在斜坡上侧向滑移，尝试调整轮胎的横向刚度

### 载具在松开油门后滑出很大距离

- 该问题很可能是由速度决定挡位的逻辑导致的——高挡位下，引擎的阻尼率对速度的影响更小，而这会导致载具无法降到更低的挡位