# Chapter 5 Transimpedance Amplifier Specifications

TIA specifications:
	1. 互阻抗：transimpedance
	2. 输入过载电流：input overload current
	3. 线性输入的最大电流：the maximum input current for linear operation
	4. 带宽：bandwidth
	5. 相位线性度：phase linearity
	6. 群延迟变化：the group-delay variation
	7. ==🔴抖动==：the jitter
	8. ==🔴等效输入噪声==：the input-referred noise current
	9. ==🔴串扰(对于多通道TIA)==：the crosstalk (for multichannel TIAs)

附加：
	1. 不同频率下的等效输入阻抗。[[#^f6f925]]
	2. APD的寄生电容，影响带宽和高频的分流
	3. ==🔴动态范围==：DR [[#^4edb52]]
	4. 最大线性输入电流(1dB压缩点) [[#^c65bf1]]
	5. ==🔴大信号恢复==
## 5.1 Transimpedance

###### Definition：输出变化和输入变化的比值

$$
Z_T = \frac{\Delta v_o}{\Delta i_I}
$$

$v_o = v_{OP} - v_{ON}$  是差分输出的跨阻增益。
$v_o = v_{OP}$  或者 $v_o =v_{ON}$  是单端输出的增益。

这两个值相差了一倍，也就是为什么单端的增益比双端的增益==🔴下降了6dB==的原因。

###### Frequency Response. 
输入阻抗的问题：
	1. 低频阻抗影响：光电二极管产生的电流都是流过TIA的
	2. 高频阻抗影响：由于光电二极管的寄生电容等寄生效应，导致对光电二极管产生的电流的分流。所以仿真不同频率下的等效输入阻抗也挺重要的。  ^f6f925

>[!注释]
>高频的分流主要是APD的寄生电容的影响，通常这个电容也会影响放大器的带宽，所以不同的论文也要说明等效的寄生电容的大小。


###### Measurement with Photodetector Simulator. 


![](assets/723b7011-3c7c-4d3b-878e-3828d2b4ad6c.png)

如图： 电测等效
若TIA的等效输入电阻很小的话，可以忽略，那么输入电流就是：

$$
I_{in} = \frac{V_I}{R_D}
$$

$C_D$ 用来模拟等效的APD寄生电容；等效的增益就是：

$$
Gain  \approx \frac{V_O}{V_I} \cdot R_D
$$

>[!note] 
>1. 50Ω：为测试仪器和同轴线提供端接匹配
>2. 耦合电容：隔离直流，让交流通过
>3.  $R_D$ ：将电压信号转化为电流信号
>4.  $C_D$ ：APD等效寄生电容
>5.  $L_B$ ：键合线的等效电感


## 5.2 Input Overload Current

Definition： 
	测得的输入电流的最大的峰峰值电流。 ==🟠要足够大，避免当收大的光信号的时候有害的脉宽失真和jitter。==

动态范围：从感应电流 $i_{sens}^{pp}$ 到过载电流 $i_{ovl}^{pp}$   ^4edb52

$$
DR = 20 \log{\frac{i_{ovl}^{pp}}{i_{sens}^{pp}}}
$$

![518](assets/471574a04290472a8406756c44d6c8d5.png)


## 5.3 Maximum Input Current for Linear Operation

Definition：如下图：最大的线性输入电流 ^c65bf1

增益下降1dB时候的峰值输入电流：
	测试：逐渐增加输入电流，在增益达到了正常增益的-1dB的时候的峰峰值电流就是最大的线性输入电流。

注：
	设小信号增益为 $R_{T0}$ :
	$$
	20 \log(\frac{|R_{T}|}{|R_{T0}|}) = -1
	$$
	因此：
	$$
	|R_{T}| = 10^{\frac{-1}{20}}|R_{T}| \approx 0.891|R_{T0}|
	$$

也就是输入信号再增加输出信号幅值增加的变少了，这时候输出信号的幅值是正常 $I_{in} \times Gain$ 的0.891，也就是下降了11%。



![](assets/09028ecbcce7c7f9ffb826fc878eea6d.png)


![](assets/84aae9a0-9eb5-4df5-a257-b2d2881be10b.png)


## 5.4 Bandwidth


Definition：
	互阻抗达到上限频率，比中频值下降-3dB的频率。

带宽影响：
	1. 带宽决定了码间干扰和信号对噪声的拾取。
	2. 光系统中：接收器带宽直接形象了需要的OSNR

peaking：为保持信号低失真，需要保持一个平坦的频率曲线(没有peaking)


## 5.5 Phase Linearity and Group-Delay Variation(小信号)

Definition：Phase Linearity
	相位线性度(相位失真)： $\Delta \phi$ 为==🔴感兴趣带宽内==相位与线性相位的最大偏差。

Definition：Group-Delay (envelope(包络) delay) Variation
	群延迟变化 $\Delta \tau$ ：  群延迟与==🔴感兴趣带宽内==恒定群延迟的最大偏差

![627](assets/b679282b34bc31e1101db1cd431eadfd.png)


单极点系统的群延迟和相位：

![](assets/046b016e-01ad-43e5-8d72-a12071f1433c.png)

![](assets/4eb3846b-7932-4ee9-93ad-4574de2efce1.png)

>[!note]
>当极点随着 $R_T$ 变化而变化的时候，群延迟也会发生变化


## 5.6 Timing jitter (附录C讨论了抖动和抖动的类型)


![](assets/d069592f-3b33-46d1-91fe-cc6ce16ea8b2.png)


## 5.7 Input-Referred Noise Current

等效输入噪声：
	1. 噪声电流值取决于源阻抗(光电探测器的阻抗)
	2. 光电探测器的寄生电容和封装的寄生，这个影响的是高频的等效输入电流噪声
	

![](assets/c6df60e7-4c8f-403c-9f6b-202d4b77e0cb.png)

Input-Referred Noise Current PSD.：如上图
	Noise current PSDs are measured in $pA^2/Hz$ 
	Noise current densities are measured in $pA/\sqrt{Hz}$  

Input-Referred RMS Noise Current.：
	这个与灵敏度相关，并且可以直接用数字表示的。
	输入参考rms电流或者总输入参考噪声电流是通过将rms总输出噪声电压除以TIA中的互阻抗值来确定的：而rms输出噪声电压是通过对输出参考噪声电压PSD进行积分并取其平方根来获得的：
		$$
		i_{n,TIA}^{rms} = \frac{v_{n,TIA}^{rms}}{R_T} = \frac{1}{R_T} \sqrt{\int_0^{f_u} |Z_{T}(f)|^2\cdot I_{n,TIA}^2(f)\,df}
		$$
		这里的积分上限一般取到2BW就好了。
		输入等效rms噪声电流直接决定了TIA的灵敏度：
			$$
			i_{sens}^{pp} = 2Q \ i_{n,TIA}^{rms}
			$$

Averaged Input-Referred Noise Current Density.：
	就是rms噪声电流在噪声带宽上的归一化的结果：
		$$
		i_{n,TIA}^{avg} = \frac{v_{n,TIA}^{rms}}{\sqrt{BW_n}} = \sqrt{\frac{\int_0^{f_u} |Z_{T}(f)|^2\cdot I_{n,TIA}^2(f)\,df}{\int_0^{f_u} |Z_{T}(f)|^2\,df}}
		$$
		这个值的含义：
			可以解释为白噪声源的噪声电流密度，必须应用于无噪声TIA的输入，才能再现真实TIA的rms输入噪声(但不是其频谱分布)。

![](assets/0205ca86-23fe-44b3-85a3-7b442081976d.png)


Measurement：
	测量等效的输出参考噪声电压，然后在用互阻抗等效到输入端。

使用频谱分析仪测量输出噪声电压PSD，如果频谱分析仪的本底噪声太高，可以在TIA输出和分析之间插入宽带低噪声放大器：
	1. 光电二极管是不给光的，或者使用等效阻抗进行端接
	2.  为得到TIA的噪声，需要减去宽带放大器的噪声和频谱分析仪产生的噪声。再等效回输入

![](assets/9551ee41-d620-4bce-9fb1-6da0769a8e84.png)



## 5.8 Crosstalk

Definition：
	多通道的系统中，在一个通道输入信号的时候，相邻通道会被干扰产生一个串扰信号。

![](assets/5b2f2b61790af26a364b16548eac9743.png)

公式定义：是通道的峰峰值的比值


$$
XT_n = \frac{v_{Xn}^{pp}}{v_{ASn}^{pp}} \to 20\log(XT)
$$

其中： $v_{Xn}$ 是受干扰通道产生的电压，  $v_{ASn}$  是干扰源通道的输出信号

总串扰电压：

$$
v_X^{pp} = \sum_{n}v_{Xn}^{pp} = \sum_{n}XT_n \cdot v_{ASn}^{pp}
$$

特殊情况，N个主要通过到引起的串扰，忽略其他通道：

$$
v_X^{pp} = N \cdot XT_n \cdot v_{ASn}^{pp}
$$

# Chapter 6 Basic Transimpedance Amplifier Design

## 6.1 Low- and High-Impedance Front-Ends

![](assets/ff5bf4a6-0534-4a1a-86d7-e0a51c606f8b.png)


![](assets/7a0cbb4f-b56c-4830-b23f-e2c2935314a0.png)

如果只有一个极点的情况下，那么放大器的带宽如上所示。

## 6.2 Shunt-Feedback TIA

并联负反馈电路：下面的是考虑的放大器A的输出电阻为0的时候  [[笔算过程.md#^90caaf]]

![](assets/fb06f578-2f26-4e23-9cbf-fa0317beb562.png)

![](assets/4c2c985a-72d9-4017-8b72-cdaf82bcdc93.png) ^049e34

其中 $T_A$ 为 开环放大器的极点。

**Amplifier Bandwidth Requirements.：**
选择的是巴特沃兹(Butterworth)滤波器
	可以得到的是：
		$$
		Q = \frac{1}{\sqrt{2}}
		$$
	根据上面的式子(6.11)：且 $A_0 \gg 1$    ,  $T_A \ll R_F C_T$  ==🔴下面的公式是一个近似值==。
		$$
		f_A = \frac{2A_0}{2 \pi R_F C_T}  ----(6.12)
		$$
	从这个公式可以看出，如果我们选择巴特沃兹滤波器的话；就需要 ==🔴$f_A$ (在求环路增益(即开环的时候)的时候由输出电阻和电容引入的极点，是放大器没有反馈环路时候的极点，也就stb仿真的时候的第二个极点的位置)需要是TIA 闭环带宽的两倍。==

![](assets/54316f1c-7f00-4177-a0cc-463c8f9f4edf.png)

>[!note]
>如果选择的是三阶的贝塞尔滤波器，即 ==🔴$Q = \frac{1}{\sqrt{3}}$ 则需要 $f_A$ 是闭环TIA带宽的3倍。==这样的话功耗会更高。所以巴特沃兹滤波器是很好的选择。
 
所以：稳定性好就需要Q值很低，也就是极点的间距变大。

**TIA Bandwidth：**
书中给到：(假设是巴特沃兹响应)
	从式子(6.8)得到 $BW_{3dB} = \frac{\omega_0}{2 \pi}$  这个 $\omega_0$ 就是式子 (6.10) 中的，通过式子 (6.12)可知 $f_A = \frac{2A_0}{2 \pi R_F C_T}$ 就得到了 3dB的带宽。(前提是传递函数的响应是巴特沃兹响应)

![](assets/526479ff-8f2e-47e9-b899-faaa26f5aa6d.png) ^d42f8b

>[!note] 重点
>可以发现和单极点系统相比，公式(6.4)；可以发现==🔴巴特沃兹滤波器的带宽增加了约 $\sqrt{2}$ 倍==

推导：
	给出巴特沃兹滤波器的传递函数： $Q = \frac{1}{\sqrt{2}}$
	$$
	Z_T(s)=-R_T\cdot\frac{1}{1+\frac{s}{\omega_0 Q}+\frac{s^2}{\omega_0^2}}
	$$
	令： $s = j\omega$  可得：
	$$
	|Z_{T}(j\omega)| = \frac{R_T}{\sqrt{1 + (\frac{\omega_{3dB}}{\omega_{0}})^4}}
	$$
	再去寻找-3dB点，也就是放大器的带宽：
	$$
	\frac{R_T}{\sqrt{1 + (\frac{\omega_{3dB}}{\omega_{0}})^4}} = \frac{R_T}{\sqrt{2}}
	$$
	解方程得：
	$$
	\omega_{3dB} = \omega_0
	$$
	这个就是上面提高的带宽为二阶系统的特征频率的原因。

**Transimpedance Limit. ：**
- 还是假设这个系统是巴特沃兹滤波器：
	- 通过式(6.9)和(6.10)可以得到：
		- ![](assets/6db2639d-b404-4f57-b4e9-6bf72c75b9e1.png)^fun6-14
		- 这个公式给出了：
			- 如果 $A_0 f_A$ (这里的这个应该是==🔴前置放大器在不添加任何其他器件的时候的GBW==)和 $C_T$ 是固定的，那么就可以判断带宽 $BW$ 和 $R_T$ 之间的关系了。也就是TIA的增益和带宽之间的一个tradeoff
		- ![](assets/4ac895af-cd05-4974-a372-0e6c28da5070.png)
		这个图给出了公式(6.14)的曲线：
			==🔴通过这个曲线和公式可以在设计之前对互阻抗等参数进行估计。==


**Input Impedance.：**
	 频率对等效输入阻抗的影响：
		 1. 低频： $R_I = \frac{R_F}{1+A_0}$
		 2. 频率相关： $A_{s} = \frac{A_0}{1+sT_A}$  代入
			 $$
			 Z_I(S) = \frac{Z_T(s)}{-A_(s)} = \frac{R_F}{A_0 + 1}\cdot \frac{1 + sT_A}{1+ 2/(\omega_0Q) + s^2/\omega^2}   
			 $$
			 将 $C_T$ 分离出来：等效输入电容和一个从TIA输入端口看图的等效电阻
			 $$
			 Z_I(S) =\frac{1}{sC_T} || \frac{R_F}{A_0 + 1}\cdot \frac{1 + sT_A}{1+ sT_A/(A_0+1)}
			 $$
			 这个表达式的右侧，随着频率的上升，先碰到零点，然后再碰到极点。先上升后平


**Effects of Nonzero Amplifier Output Impedance.** ：在这里考虑了放大器的输出电阻存在的情况
	如下图：这里的
	![](assets/2abea245-721b-48a0-859b-e4917e6596e9.png)
	上图是放大器的等效电路。
	表达式如下图：
	![](assets/450161f7-3068-462d-85c1-3be161210f5d.png)
	其中：$A_0^{'}$ 是无负载的时候放大器的增益 $T_A^{'}$ 是放大器无负载的时候的时间常数。
		和公式6-8到6-11比较 [[#^049e34]]  假设： $A_0= A_0^{'}$ 的条件下
			1. 两个跨阻的表达式都是含有两个极点，但是没有零点的
			2. DC的跨阻增益减小了 $1-\frac{R_L}{A_0^{'}R_F}$  
			3. 极点频率 $\omega_0$ 也是没有变的
			4. 同时假设： $T_A= T_A^{'}$  同时 $R_F C_T = T_A^{'}$  ，可以知道Q缩小了 $\frac{R_F}{R_F+R_L}$ 
	通过24和25式可以得到跨阻限制：
		![](assets/7f1b7e95-b2f2-4710-a914-bb3598dc00a6.png)
		上式分为了两部分：零输出阻抗的情况和引人入输出阻抗的时候导致互阻抗衰减的情况。
		>[!note] 
		>随着 $R_L$ 的增加衰减也随之增加的，$R_T$  的限制也是随之下降的。
		>当 $A_0^{'}R_F \gg R_L$ 或者 $g_m^{'}R_F \gg 1$ 是是可以忽略 $R_T$ 带来的衰减的。

>[!note] 
>对任意一个跨阻放大器，当 $R_F \gg R_L$ 的时候，输出阻抗的影响可以忽略不计。

**Voltage Amplifiers with Nondominant Poles.：**

![](assets/c1c01248-1f55-4832-ab99-ea9cf8458e0f.png)^fig6-11

如图是放大器的环路零极点情况：
	其中： $f_I = \frac{1}{2\pi R_F C_T}$  $f_A = \frac{1}{2\pi T_A}$  $f_{A2} = \frac{1}{2\pi T_{A2}}$ 
	![](assets/1c7f1b49-7f19-4bf6-a752-5957a776ea16.png)
	第二个非主极点引入的相移。
		如何提高稳定性：
			优点
				1. 将 $f_A$ 放到更高的频率
				2. 使用小的 $C_F$ 电容和反馈电阻并联，引入一个零点 $\frac{1}{2\pi R_F C_F}$  可以用来补偿非主极点的频率**==🔴(文中提到这个零点称为是phantom zero)==**  在闭环响应中消失。(因为闭环的时候这个电容并没有引入零点，计算验证过了只是闭环的带宽的几点带内容上面增加了一个(1+A)CF)  [[笔算过程.md#^42588f]]
			缺点
				降低了互阻抗限制

>[!note] 反馈电容
>反馈电容对于具有可变反馈电阻的TIA很有用，可以通过改变反馈电容和反馈电阻保持在所有的增益下维持稳定和恒定的带宽。


## 6.3 Noise Analysis

![](assets/dbbaad7c-b23e-469a-a998-8c6a5eff057a.png) ^5bbc28


**Input-Referral Function. ：**
	==🔴**讲了一个噪声等效的方法，可以学习，并要掌握：**==
			原理：首先记录噪声在输入引起的电压(就是输出产生这个电流所需的输入电压)，然后在输入端加一个等效的输入电流，然后调整这个电流看等效输出，当等效输出为0的时候说明，加的这个电流就是等效的输入噪声电流。
		![239](assets/5ea5a099-b6db-4909-a8d7-622818d95767.png)
		1. 从漏注入的电流求此时栅极的电压，这个电压是由噪声产生的
			$$
			i_{n,D} = g_m \Delta v_g -\frac{\Delta v_g}{R_F} -C{gd} \cdot \Delta v_g
			$$
		2. 用栅极电压求输入的电流，这里的栅极电压是由，当输出电压等于噪声电压产生的输出电压的时候的输入电压。也就是输出交流地。(这里的 $C_T$ 就包含了 $C_D,C_{gs},C_{ds}$ )
			$$
			-i_{n,in} = (\frac{1}{R_F}+ SC_T) \Delta v_g
			$$
		3. 联立两个公式：
			$$
			\frac{i_{n,D}}{i_{n,in}} =\frac{g_m-\frac{1}{R_F}-sC_{gd}}{\frac{1}{R_F}+ SC_T} \approx \frac{g_m R_F(1-\frac{sC_{gd}}{g_m})}{1+ sC_T R_F}\approx  \frac{g_m R_F}{1+ sC_T R_F}
			$$
- 书中的： （使用的是传递函数的倒数）

![](assets/ccdbdd45-92ef-4c06-b789-060ad8a8c2b6.png)

>[!note] 完整的解释
>- 图6.13 [[#^5bbc28]] 中的负载电阻为 $R_D$ 
>- 用小写电压分别表示栅压、漏压和总输出电压。源极接地。现在调节辅助输入电流，使总输出恰好为零，于是有：
>	$$	
v_s=0,\qquad v_{gs}=v_g,\qquad v_d=v_o=0.
>	$$
>- 对输出节点列写 KCL 方程：
>	$$
i_{n,D}+g_m v_g+sC_{gd}(v_d-v_g)+\frac{v_d}{R_D} - \frac{v_g}{R_F}=0
>	$$
>- 注意第三项的电压顺序。我们站在漏极看，规定电容电流**从漏极流向栅极**，因此要用**漏压减栅压**。把零漏压代入式：
>	$$
\begin{aligned}
i_{n,D}+g_m v_g+sC_{gd}(0-v_g)+\frac{0}{R_D}- \frac{v_g}{R_F} &=0,\\
i_{n,D}+(-\frac{1}{R_F} + g_m-sC_{gd})v_g &=0,
\\v_g &=-\frac{i_{n,D}}{-\frac{1}{R_F} + g_m-sC_{gd}}.
\end{aligned}
>	$$
>- 对输入栅极列KCL方程：
>	$$
i_{n,\mathrm{TIA}}+sC_Dv_g+sC_{gs}v_g+sC_{gd}(v_g-v_d)+\frac{v_g-v_o}{R_F}=0.
>	$$
>- 代入零漏压和零输出电压，此时输入源就是用来抵消输出的辅助源。把其余各项移到等号右边，再提取栅压，得到：
>	$$
\begin{aligned}
i_{n,\mathrm{TIA}}^{(\mathrm{null})}&=-\left(sC_Dv_g+sC_{gs}v_g+sC_{gd}v_g+\frac{v_g}{R_F}\right) \\[3pt]
&=-\left[\frac{1}{R_F}+s(C_D+C_{gs}+C_{gd})\right]v_g
\end{aligned}
>	$$
>- 整理的到：
>	$$
\begin{aligned}
\frac{i_{n,\mathrm{TIA}}^{(\mathrm{null})}}{i_{n,D}}&=-\left(\frac{1}{R_F}+s\widetilde{C}_T\right)\left(-\frac{1}{g_m-sC_{gd}}\right)
\\[4pt]
&=\frac{1+sR_F\widetilde{C}_T}{R_F(g_m-sC_{gd})}.
\end{aligned}
>	$$
>-再去符号，提出分母中的跨导：
>	$$
\boxed{H_D^{-1}(s)=-\frac{sR_F\widetilde{C}_T+1}{g_mR_F\left(1-\dfrac{sC_{gd}}{g_m}\right)}\approx-\frac{sR_F\widetilde{C}_T+1}{g_mR_F}}
>	$$



- **Input-Referred Drain Noise.**
	- 这里求MOS管的等效输入噪声：
		- ![](assets/d6fd30cf-4e02-454d-a431-066b06d58c0b.png)^fun6-44
		

- **Putting It All Together. ：**
	- 把所有的噪声放到一起：
	- ![](assets/63defe30-fb38-4428-a3b8-07ed879847c3.png)^fun6-45
	- 这里少了一项6.44的最后一项。其中第二项我们可以省略不考虑 ^785176

>[!notice] 
>如果图6.13中的mos上面的负载是一个电阻 $R_D$ 的话那么这个电阻的噪声就是：
>	首先是： $R_D$ 产生的噪声等效到输入，第一个公式是电阻 $R_D$ 在输出端产生的噪声等效到输入端后的电压值；第二个公式是没有噪声的时候在输入端加一个电压，然后在输出端产生和电阻 $R_D$ 一样的噪声电流。第三个是噪声的传递函数，就可以的到了电阻等效到输入端的电流噪声(与频率无关)
>	$$
>	\begin{gather}
>	\Delta V_g \cdot g_m = i_{n,R_D} \\[4pt]
>	\frac{\Delta V_g}{R_F} = i_n \\[4pt]  
>	\frac{i_{n,R_D}}{i_n} = g_m R_F \\[4pt]
>	i_{n,R_D} = \frac{4KT}{R_D R_F^2 g_m^2} 
>	\end{gather}
>	$$
>- 也可以这样理解， $R_D$ 的噪声是 $\frac{4KT}{R_D}$ 乘输出电阻 $1/g_m$ 再除跨导增益 $R_F$ 也是上面的结果

将电阻的和式 [[#^fun6-45]] 放到一起就是完整的噪声了。这就是图  [[#^5bbc28]] 负载为电阻时的等效输入噪声
	$$
	I_{n,TIA}^2(f) = \frac{4KT}{R_F} + 2qI_G + 4KT\gamma\frac{(2\pi C_T)^2}{g_m}f^2 +\frac{ 4KT\gamma}{g_m R_F^2} + \frac{4KT}{R_D R_F^2 g_m^2} 
 	$$

>[!note]
>==🔴这里的最后两项的值和第一项相比，当 $g_m R_F \gg \gamma$ 的时候是可以省略的，同样最后一项也可以省略。==

图的形式表示等效输入噪声：

![](assets/4c1bc7fc-9701-4dcf-8102-80104c7e7c73.png)

图(a) 表示的是等效输入噪声电流的频谱
	由公式  [[#^fun6-44]]  和 [[#^fun6-45]] 可知，当在低频的时候mos的噪声是小于电阻的热噪声的，然后当到达 $f_I = \frac{1}{2\pi R_F C_T}$ 的时候也就是( $H(s)^{-1}$ )  的零点的时候开始上升，==🔴其中 $f_{c2}$ 就是在反馈电阻的热噪声和mos的噪声相等的时候计算出的频率值。==

图(b) 表示的是等效输出噪声电压的频谱(巴特沃兹相同)
	前面和等效输入电流的趋势相同，但是由于是二阶的巴特沃兹滤波器，所以在放大器的带宽处开始下降，也就是碰到了两个极点。带宽 $BW_{3dB}$  [[#^d42f8b]]


- **Second-Order Effects.** ：
	1. ==🔴栅极的等效电阻也会产生噪声==，特别是在纳米技术中具有最小长度和最大宽度的mos的栅电阻Rg，添加参考噪声 $4KT R_g (2\pi f)^2 C_D^2$  
		==🔴可以通过指状的版图布局来降低这个等效的电阻==，通常是可以忽略的。(就是拆分为多个管子并联的形式，可以降低栅极的等效电阻，因为拆分之后就是多个电阻的并联形式)
	2. 还指出了负载电阻的噪声，也就是我上面等效的 $R_D$ 的噪声。


**Input-Referred Noise Current PSD of a BJT Front-End.：**

![](assets/0a4ed332-96e0-469a-8a60-7fedb5591d18.png)

==🔴BJT的噪声等效计算：== 这里也采用了等效的方式
	1. 主要是产生的散粒噪声： $2qI_C$ 
	![](assets/4c8564ad-f797-4237-a6b6-aca492da010e.png)
	这个等式忽略了 $R_b$ 的影响，所以H和公式6.43(也就是mos的一样) #gl
	2. 由于 $R_b$ 的值是远大于mos的栅极电阻产生的噪声，计算 $R_b$  产生的噪声：
		首先计算H：
			![252](assets/a2bd2dc03a9c03bc0cfc2b2acc0dd732.png)
			每个参数的含义：
				1. $i_{n,R_b}$ 是电阻的等效噪声电流，$i_{b,N}$ 是等效的输入电流。$i_{b,E}$ 等效到数入端的噪声电流。 #gl
			首先是： $i_{n,R_b}$ 存在的时候，电阻 $R_b$ 上的总电流为：
			$$
			i_{b,N} = \frac{V_X-V_b}{R_b} + i_{n,R_b}
			$$
			去掉电阻 $R_b$ 的电流噪声源，调整  $V_X$ 的大小使两次的 $V_b$ 相等：
				$$
				
\begin{aligned}
i_{b,\mathrm E}
&=\frac{V_{X1}-V_{b}}{R_b}
\end{aligned}
				$$
			两式子联立可以得到：(这是为了使 $V_b$ 为0做需要的电流)
				$$
					\begin{aligned}
0=i_{b,E}-i_{b,N}&=\frac{V_{X1}-V_{X}}{R_b}-i_{n,R_b},\\[4pt]
V_{X1}-V_{X}
&=R_b\,i_{n,R_b}
\end{aligned}
					$$
			再计算维持这个电压所需要的电流：
			$$
\begin{aligned}
0 &=\frac{V_{X}-V_{o}}{R_F}+sC_D V_{X}+i_{b,\mathrm N},\\
0 &=\frac{V_{X1}-V_{o}}{R_F}+sC_D V_{X1}+i_{b,\mathrm E}+i_{n,\mathrm{in},R_b}.
\end{aligned}
			$$
			其中 $i_{b,N}$ 和 $i_{b,E}$ 相等，联立两个方程就得到了书上的公式：
			$$
\begin{aligned}
0 &=\left(\frac{1}{R_F}+sC_D\right)\bigl(v_{x,\mathrm E}-v_{x,\mathrm N}\bigr)+i_{n,\mathrm{in},R_b},\\[4pt]
H_{R_b}^{-1}(s)
&\equiv\frac{i_{n,\mathrm{in},R_b}}{i_{n,R_b}}
=-R_b\left(\frac{1}{R_F}+sC_D\right)
\end{aligned}
			$$
			![](assets/75f857df-6fd9-4046-832b-50506b260531.png)
			也就得到了 $R_b$ 的等效输入噪声电流。

- 总噪声：
	- ![](assets/22e14a9a-5b1c-4507-935b-4310208dc392.png)^fun6-48
	- 第一项是反馈电阻的热噪声，第二项是基极的散粒噪声(也是白噪声)，第三项是管子的散粒噪声，第四项是基极电阻的噪声。 ^aac0e9

>[!note]
>==🔴假设：$(g_mR_F)^2\gg \beta$ ，忽略了式6.46和式6.47的后两项。==


- **Input-Referred RMS Noise Current and Noise Bandwidths.**
	- 等效输入噪声电流的功率谱分为白噪声和 $f^2$ 噪声部分： $I_{n,TIA}^2 = \alpha_0 + \alpha_2f^2$  对此式积分
		$$
		\overline{I_{n,TIA}^2} = \alpha_0\cdot{BW_n} + \alpha_2f^2\cdot{BW_{n_2}^3}
		$$
		- ![](assets/e38fc775-f630-4430-92fd-c15268fdd4ba.png)
		 $BW_n$ 是白噪声的带宽； $BW_{n_2} ^3$ 是  $f^2$  噪声的带宽。 #gl
	- 通过公式6.8可以计算出两个噪声的带宽： [[#^049e34]] 
		- ![](assets/1155263c-8e43-4254-bee8-e1d1a574d1b7.png|)
			- 两个公式的推导：就是二阶传递函数进行积分然后解除来的：
				- ![](assets/9c902c03-2a31-46a9-8d4f-0e21ae3fd304.png|)^funH2H3
				- ==🔴当系统是巴特沃兹滤波器的时候 $Q = 1/\sqrt{2}$ 也就是 $\rho(Q) = 1$== 
				- ![](assets/838fd9c66dff0f01834973c6894ed5bc.png|)
				- ![](assets/24fcfa65373fe01694184944e3dd2eb3.png|)
				- ![](assets/af0e93ff-bb97-4809-ac3b-02e4c4ba6249.png|)^H8H9
		- 再将前面计算的并联负反馈的总噪声代入：mos作为内部放大器的输入 [[#^785176]]
			- ![](assets/51342822-8a2a-428e-b197-62b88564f651.png|) ^fun6-52
		- 再将前面计算的并联负反馈的总噪声代入：BJT作为内部放大器的输入 [[#^aac0e9]]
			-  ![](assets/a30b989b-2af6-4b27-a815-d06bfb61709b.png)^fun6-53
 


## 6.4 Noise Optimization 噪声优化
- **Noise Optimization of a TIA with FET Front-End. ：** 
	- 由公式 [[#^fun6-52]] 可得： 令 $C_T = C_D + C_I$  ; $C_I = C_{gs} + C_{gd}$  不包含密勒补偿项(mos的噪声)
		- ![](assets/08cf19b7-55d8-43d1-9ee1-27ca80765305.png|)^fun6-56
		- 由上述的公式可以得到：
			1. 第一项可知，将 $R_F$ 设置的足够大，但是 $R_F$ 也会限制TIA的带宽 #gl
			2.  第二项可知，如何第一项比这一项很大的话就可以忽略了(两项都是热噪声)
				$$
				\frac{4KT}{R_F} \gg 2qI_G \to I_G \ll \frac{2V_T}{R_F}
				$$
				满足这个就可以忽略 #gl 
			3. 第三项可知
				1. ==🔴等效输入噪声会随着 $C_D$ 增加的，所以我们需要最小化光电探测器的电容和焊盘，ESD保护以与其并联的所有电容。==
				2. 输入噪声同样的也会随着等效输入电容的增加而增加， 但是等效输入电容的增加也会导致等效的gm的增加， $g_m = 2 \pi f_T C_I$ 我们需要最小化整个表达式 $(C_D + C_I)2/g_m$  首先需要一个高的 $f_T$   我们可以将式 [[#^fun6-56]] 的第三项重写：
					- ![](assets/5c601438-e4f4-43d5-926d-15c9234f5208.png|)
					这个方程对 $C_I$ 求导，可以得到一个峰值(噪声的最小值) 
					- ![](assets/e1b2b98f-686e-4c9d-be02-ca541e955059.png|)^fig619
					- 噪声变为了：
						$$
						\overline{i_{n,TIA,3}^2} = 4C_D \xi
						$$
						

>[!note] 直观解释
>从非常小的 $C_I$ 开始，输入电容的增加和 $g_m$ 的增加相比，跨导的增加大于等效输入电容的增加，所以整体的噪声是下降的状态，当达到一个极值点的时候，等效电容的增加和跨导的增加相比，跨导的增加的量已经小于等效电容的增加的量了，所以等效输入噪声是在上升的。
>==🔴说白了就是开始的时候跨导的收益大于输入电容，然后到极值点的时候跨导的收益变小了。==

>[!question] 问题
>你看哈，如果我的55nm的Cox的值是 $18fF/ \mu m^2$ , 我的沟道选择是 120nm，那么我的等效输入电容在达到2pF 的时候我的管子的 W 要达到 1388μm，这显然电流是特别大的。


- **Power Considerations.：**
	- 从 图6.19 [[#^fig619]] 可知，当 $C_I/C_D$ 的值为1的时候是噪声最小的时候，但是呢这样的取值也就是我上面的问题，他的功耗是很大的。所以需要对噪声和功耗进行折中。
		- 我们缩小电容的比例，发现功耗缩小了50%，但是呢噪声只增加了一点点，所以这样的选择是最优的，我么需要找到一个功耗和噪声最优的点。 #gl 
	- 书中举例：
		- ![](assets/353f1039-6269-46ae-a548-12dccde2ec14.png)



- **Effect of Feedback-Resistor Noise on the Optimum.：**
	- 我们将 $R_F$ 也添加到固定的列表中，在改变 $C_I$ 的时候是否可以同时保持 $R_F$ 和 $BW$ 不变呢？ ^logic
		- 如果我们保持 开环的输入极点 $f_I = \frac{1}{2 \pi R_F (C_I + C_D)}$  和开环的输出极点 $f_A = \frac{1}{2 \pi T_A}$ 并且 $A_0$ 不变，则整个开环或者闭环的频率响应是不变的。 
		- 但是为了降低等效的输出噪声，我们就要增加  $C_I$ ，为了保证别的条件不变，就要降低反馈电阻  $R_F$  。
			1. 要是增加mos的W(也就是 $C_I$ ) ，就必须减小  $R_F$ 
			2. 要是增加mos的W(也就是 $g_m$ ) ，就需要减小 等效的输出电阻 以保证  $A_0$ 不变，并增加 负载电阻  $C_L$ 以保证输出点的极点不发行变化( $f_A = \frac{1}{2 \pi R_L C_L}$) 
			- ![](assets/fb2d411a-cc86-48df-b504-fe004e941022.png|)^fun6-59
			- 公式[[#^fun6-56]] 的第一项就为了和 $C_I$ 的相关项：
				- ![](assets/b14b4a83-410c-4e36-ba2a-82cb858e6d79.png|)^fun6-61
				- 上面的公式对 $C_I$ 求导，找极限。
				- ![](assets/3e9cdff3-58fa-48bb-9dcc-750a3ec1161b.png|) ^fun6-62
				由公式可以看出：最优的情况是等效的输入电容是小于 $C_D$ 的，因为较小的输入电容是允许有大的反馈电阻的。
				- 化简公式6.62：
					1. 还是假设为二级的巴尔沃兹滤波器，公式6.10和6.11([[#^049e34]])，用 $A_0f_A,BW_{3dB},Q = 1/\sqrt{2}$  表示  $f_I$  ；可以得到 $f_I =BW_{3dB}^2 /(A_0f_A)$ 
					2. 将公式 6.61和6.62和附录中的公式 [[#^H8H9]]
				- ![](assets/769befe4-76ef-4c2b-9902-36a0f5bec8f7.png)


- **Noise after Optimization; Figure of Merit. ：**
	- 将公式 [[#^fun6-62]]  带入公式  [[#^fun6-61]]  中可以得到：
		- 
		  $$
		  \overline{i_{n,TIA}^2} = (1+\frac{1}{\psi})^2 C_D \xi_2
		  $$
	- 再将 $Q = 1\sqrt{2}$ 代入公式 [[#^funH2H3]]  ；将  [[#^fun6-61]]  代入上式可得：
		-  ![](assets/cba0ca34-6fa4-42ca-b6ad-7ff1e1c8a723.png|)
		  这个公式表明： $\frac{\gamma C_D}{f_T}$ 可以作为品质因数，采用该优值较高的工艺，可以实现低噪声跨阻放大器。
		- >[!notice] 
		  >注意这里的优化是基于固定的增益带宽积( $A_0 f_A$ ) ；具有单极点的TIA的互阻抗的限制方程([[#^fun6-14]])可知，互阻抗的大小和 $BW_{3dB}^{-2}$ 有关。反过来 $R_F$ 的也大致按照  $BW_{3dB}^{-2}$  缩放(假设 $BW_{3dB}^2$  不太接近  $A_0 f_A$  使得 $A_0/(A_0 +1)\approx 1$ )， ==🔴因此反馈电阻的噪声大约和带宽的三次方成正比，和mos的噪声相似。== #gl 
		- mos和 $R_F$ 分别占总噪声的比例：
			1. mos大约占了 $\psi$
			2.  $R_F$ 大约占了 $1 - \psi$
		


- **Second-Order Effects. :(第二级的影响)**
	- 在较低的前级增益中，负载的噪声和后级的等效输入噪声对整个TIA放大器的噪声的影响
		1. 就是利用了增益 $\gamma \gg 1/g_mR_L$ 来忽略 负载电阻的影响，但是这样的话就会要求增加跨导，mos的尺寸增加同时等效的电容也会增加， $\psi$ 的值也会增加。
		2. 如果将后级的等效噪声包括在内，最佳值会向高的 $R_F$ 的方向移动；按照这个逻辑([[#^logic]])也就是向着小的等效的输入电容方向移动。 ==🔴因为后级的噪声是需要除以前一级的增益的。== 
	- 考虑后置放大器的带宽的限制：最佳mos尺寸会向更小的方向移动。
		- 后置放大器对前面的噪声的影响很小，但是会对组合的带宽的影响很大。
			- 举例：
				- 如果同样是二阶的巴特沃兹滤波器且带宽相同，那么组合在一起的话带宽就会下降到原来的80%；噪声带宽 $BW_n \ BW_{n2}$  分别下降为75%和63%.
					- 添加这样的放大器的时候，由于大多数的mos的咋搜额会给你位于高频且带宽缩小，这是 $R_F$ 的噪声就变的重要。最佳的方案会向大的 $R_F$ 方向移动，mos的尺寸就会变小。

>[!note] 说明还是要看哪一个东西对噪声的贡献比较大，然后根据噪声的贡献对电路做出调整
>1. 负载电阻的影响，是通过增加gm来实现降低的，但是mos的电容也会增加。 $\psi$ 的值也会增加
>2. 对于后级的噪声，是通过增加  $R_F$ 来降低的。
>3. 后级放大器对总带宽的影响：带宽变小，  $R_F$ 噪声影响变大，需要增加 $R_F$ ，mos的尺寸也会变小，这样的话$\psi$ 的值也会向左移动也就是变小。


>[!summary] mos的噪声优化的总结 (二阶的巴特沃兹滤波器)
>- 参数的定义：
>	- 如图：[[#^fig6-11]]  $f_I = \frac{1}{2 \pi R_F (C_I + C_D)}$  开环时环路的主极点，也就是放大器的反馈电阻和输入电容形成的极点。
>	- 如图：[[#^fig6-11]] $f_A = \frac{1}{2\pi T_A}$  $f_A = \frac{2A_0}{2 \pi R_F C_T}$开环是环路的第二极点，也就是放大器的输出点的极点。
>	-  带宽 [[#^d42f8b]]   $BW_{3dB} = \frac{\sqrt{2A_0(A_0 +1)}}{2 \pi R_T C_T}$ 


- 这个是噪声优化的思路：
	- ![](assets/Pasted%20image%2020261125212439.png)
	- 其中


- **Noise Optimization of a TIA with BJT Front-End. ：**
	- 由公式 [[#^fun6-53]] 可知，BJT的单端的等效输入电流噪声：
		- ![](assets/138a37a5-0094-4d6a-9aa7-41ff75131c09.png|)^fun6-66
		-  $C_I$ 是BJT的输入电容， $C_I = C_{be} + C_{bc}$ 没有密勒补偿项。  

- 条件：优化噪声， $f_T$  和  $V_{BE}$  保持不变。 
	1. ==🔴固定==发射集的宽度： $W_E$ 
	2. ==🔴固定==集电极电流密度：$\frac{I_C}{A_E}$ ；集电极电流随着发射极面积变化，因此 $I_C \propto C_I$ ,可以写$I_C = 2 \pi f_T V_T C_I$ 
	3. ==🔴改发==射极的长度：$L_E$ ；发射极宽度固定，基极电阻 $R_b$ 与发射极长度成反比， $R_b \propto \frac{1}{C_I}$ ；可以写成 $R_b = \frac{1}{2 \pi f_{R_b} C_I}$ 其中 $f_{R_b}$ 是基极电阻引起的极点频率与 $L_E$ 无关  
	4. 跨导 $g_m$ 也随着 $C_I$ 的变化： $g_m = 2 \pi f_T C_I$  

>[!summary] 总结
>有一个变量 ： $C_I \propto A_E \propto L_E \propto \frac{1}{R_b} \propto I_C \propto g_m$
>常数： $W_E,\frac{I_C}{A_E},f_T,V_{BE},C_D,\beta$ 

- BJT 的发射极的选择
	- 通常选择最小的发射极宽度
	- BJT工作的时候接近他的最大的 $f_T$ 或者是最小的噪声系数。

 - 将约束 $I_C = 2 \pi f_T V_T C_I,g_m = 2 \pi f_T C_I,R_b = \frac{1}{2 \pi f_{R_b} C_I}$ 代入 [[#^fun6-66]] 中:
	 - ![](assets/6d8c42f0-9abd-48f3-adbe-d7b2301acd68.png)^fun6-67
	- 第一项：反馈电阻噪声、
		- 如果是恒定的增益带宽积，则需要将反馈电阻降到最小。
	- 第二项：基极电流散粒(shot noise)噪声，白噪声
		- 最优尺寸变到最小，特别是在低速的时候
	- 第三项：集电极散粒噪声
		- 和mos的时候的结果一样，系数 $(C_D + C_I)^2/C_I$ 在 $C_I = C_D$ 的时候达到最小值。
	- 第四项：基区电阻噪声
		- 将最优尺寸加到最大


- **Effect of Feedback-Resistor Noise, Base Shot Noise, and Base Resistance Noise on the Optimum.**
	- 条件： 为在优化期间，反馈电阻 $R_F$ 随着 $C_I$ 变化，我们就要保持 $GBW,A_0f_0,TIA's\ BW_{3dB},Q$ 恒定。得到公式：
		- ![](assets/a3cb2704-c18d-41b6-8645-ae450b80ad20.png)
	- 上式代入[[#^fun6-67]] 得到：
		- ![](assets/73136935-bd21-4a10-a73f-770d3ebed9d1.png)
		- 第一项：反馈由 $C_D$ 控制 (固定死了)，可以通过 $f_I$ 调整
		- 第二项：由反馈电阻噪声和基极电流的散粒噪声的 ==🔴$C_I$== 部分引起
		- 第三项：散粒噪声引起
		- 第四项：基极噪声引起
	- 所有的优化约束都合并到噪声中，并且仅保留优化变量 $C_I$ 
		- 对  $C_I$ 求导并求极值
			- ![](assets/d2546281-8dd2-4efa-9428-d063a1f1cb5b%201.png)
			-  $\psi$ 描述了最佳的   $C_I$  和  $C_D$ 之间的关系，不仅决定了器件的最佳尺寸，还决定了最佳偏置电流。
		- 使用巴特沃兹滤波器来等效： 假设 $f_I$ 和 $A_0f_0$ 不太接近， $Q=1/ \sqrt{2}$   
			- ![](assets/cb399b72-0ec7-457a-85ba-04b6ef5500ff.png)
	- 使用两个渐近线来表示上面的方程：
		1. ==🔴低速状态下==，6.73中第二项中的第一项占主导地位(也就是带宽小的时候)：得到
			- ![](assets/3e7714b5-3574-4a50-8c0d-bae6a9667b56.png|)^fun6-74
		2.  ==🔴高速状态下==， $\psi$ 随着TIA的带宽线性增加，在高速状态下接近1：
			- ![](assets/9c16521e-e395-46cd-9d70-f2db88987c36.png)


>[!note]
>- 为什么低速的TIA的最佳BJT尺寸和偏置电流较小：
> 	答：==🔴基极电流的散粒噪声成为主导一次放带宽下降==。
>	- 举例解释：公式 [[#^fun6-67]]  
>		- 第一项：由公式6.10 [[#^049e34]] 可得 $f_I\approx\frac{BW_{3\mathrm{dB}}^2}{A_0f_A}$  所以当带宽下降一半的时候，$R_F$ 增加 2倍，同时 $BW_n$ 也下降一倍，所以就是==🔴下降了 1/8.==
>		- 第二项：只有 $BW_n$ ==🔴下降的 1/2==。
>		- 第三项：噪声带宽下降了 1/8
>		- 第四项：噪声带宽下降了 1/8
>	- 条件：在已经减半的带宽下，面积和偏置电流都减半，按照公式  [[#^fun6-67]]：
>		- 第二项： 基极电流的散粒噪声，分子里的输入电容减半，噪声带宽也减半，相对于最初设计剩 1/4
>		- 第三项：集电极电流散粒噪声，足够低速的时候，假设 $C_D \gg C_I$ 分子几乎不变，但是分母电容变为1/2，噪声带宽变为1/8，总的是 1/4.
>		- 第四项：基区电阻噪声，分母电容变为1/2，噪声带宽变为1/8，总的变为1/4
>		- 第一项：反馈电阻的噪声：缩小管子几乎不会影响这个，所以就是之前的值1/8


- **Low-Noise Circuit Techniques.：噪声消除技术**
	1. 噪声匹配：在APD和TIA之间插入一个无缘的网络，通过无缘网络可以降低等效的输入噪声。6.5
	2. 噪声消除：还可以通过减去具有相同噪声波形但信号波形互补的两个电压（或电流）来降低噪声。7.24
	3. 使用另一个噪声较小的反馈元件替换噪声反馈电阻器。8.1
	4. TIA可以设计为低于目标带宽的带宽，后面跟一个恢复目标带宽的均衡器。



- **Capacitance versus Responsivity of Photodetector.：**
	- 灵敏度受什么的影响，如果 $C_D$ 和 $\mathcal{R}$ 都减小的时候接收器的灵敏度是怎么变化的？
		- ![](assets/bf1df9b4-0d1d-4f2c-b0be-833e4ed91b52.png)
		- 可见 $\overline{P_{sens}} \propto 1/\mathcal{R}$  ，但是和 电容 $C_D$ 的关系并不明显。
	- mos前端的等效输入噪声由公式 [[#^fun6-52]] 给出：如下
		- ![](assets/7273c122-9e10-4cb8-ac76-37ad735fcf8b.png)
		- 改变电容  $C_D$ 的大小我们必须固定 $BW_{3dB},Q,f_T$  
			- 第一项：与 $C_T$ 成比例变化，根据 公式 [[#^fun6-59]] 可知，当 $C_D$ 增加一倍的时候反馈电阻减小一倍，而我们将带宽固定了，所以第一项的等效噪声也相应增加了一倍。
			- 第二项：当有着大的输入电容的mos的时候说明等效的电容也在变大，也就是电流在增大，所以第二项的噪声也和 电容成正比。
			- 第三项：分子的 $g_m$ 可以使用 $f_T$ 和 $C_I$ 替换，所以这一项和 $C_T^2/C_I$ 成正比。
	- 结论：我们发现
	$$
	\overline{P_{sens}} = \frac{\sqrt{C_D}}{\mathcal{R}}
	$$
	#gl
	![](assets/b926a0c6-bbd4-4f95-ae13-6a27bdbc802b.png)


## 6.5 Noise Matching
这里先搁置




# Chapter 7 Advanced Transimpedance Amplifier Design I

## 7.1 TIA with Post Amplifier


- **Transimpedance and Bandwidth.**
	- ![](assets/d031d7e1-d099-447e-b06e-aae515def500.png)
	-  上图的级联放大器的增益为：
		- ![](assets/23ca35dc-b97b-4ac2-ac11-e89bf8175266.png)
		- 后级放大器对整体带宽的影响：(每级放大器都认为是巴特沃兹滤波器)
			- ![](assets/937bc415-871d-4783-8bf2-3bdc25b5e1c6.png)
			- 这里的开四次方是根据式 6.8 [[#^049e34]]  取模值，然后令 $\omega_0 = BW_{3dB}$ 计算得到的。

- **Transimpedance Limit.**
	-  n级级联的后级放大器，总的带宽：(还是假设每一级都是巴特沃兹响应)，每个后置放大器都是 $A_0f_A$ 的增益带宽积。
		- ![](assets/2d7debf4-ea84-4085-8b7e-8efe66ec4ac4.png)
			- 上面的方程的计算过程。这里假设每一级的增益带宽积都和第一级的增益带宽积相等。![](assets/f643b50b8db75a9fd1c428b07d4158fc.png)
		- 由上述方程可知，第一项因子随着n变小，第二项因子 $A_0 f_A/BW_{3dB}$ 随着n增大。幸运的是第二项的因子的增加速度大于第一项的减小的速度。
		- 下图是随着级数的增加，跨阻电阻的影响。
		![](assets/c7adcf12-0f0c-4930-b250-95cf945b4029.png)


- **Comparison with Multistage TIA.**
	- 在环路中添加增益剂更难，因为需要考虑环路的稳定性，但是在后面添加增益级就不需要考虑环路的稳定性了。只需保证每级都是稳定的


- **Noise Considerations.**
	- 还可以通过增加反馈电阻来减低等效的输入电流噪声。
	- 所以我们都希望 $R_F$ 尽可能的大，使得电阻的噪声较其他噪声比是小的。


- **Power Consumption, Coupling, and Stability.**
	- 一些不好的耦合：
		- 金属走线，焊盘(PAD) ，封装引脚之间的电容耦合
		- 通过芯片的基板(sub)耦合
		- 通过电源或者地连接的电感和电阻进行耦合
	- 减小这些耦合的方法：
		- 让输出和输出的PAD相距的尽可能的远，最好是在芯片的两侧。
		- 使用差分的输出信号，放置在相关路径和PAD的对称的两侧，相同的信号会被共模抑制。
		- 在PAD下面放一个埋层，减小这个PAD对衬底的影响。
		- 采用屏蔽环(衬底接触或者沟槽隔离)
		- 采用导电胶将减薄片的芯片安装在接地的平面上，提供良好的sub的连接
		- 使用片上的供电模块，减少电源的耦合，(同样可以减小串扰吧)
		- 保持较短的键合线的长度，并尽可能采用双重键合。

## 7.2 TIA with Differential Inputs and Outputs

- 优点
	- 对电源和sub的抗干扰，
	- 对寄生耦合信号的抑制
	- 有较低的偶次失真，适合线性应用
	- 和单端的相比，具有两倍的电压摆幅
	- 差分输入可以减去两个光电流，因此可以应用于具有平衡检测的接收器。
- 缺点：
	- 高功耗



- **Balanced Differential TIA with Two Photodetectors.**
	- ![](assets/5fa9b389-2603-40ba-8408-849729186008.png)
	- 

- **Balanced Differential TIA with One Photodetector.**
	- 使用新的方案替代另一个光电探测器，并不影响抗造的性能。如下图：
		- ![](assets/4cf4ee75-dffb-4205-8c40-39f256cacaac.png)^fig7-5
		- 缺点：
			1.  $C_R$ 和 $C_D$ 的匹配不完美，TIA的反相输入和同相输入的电源噪声耦合略有不用，导致噪声消除不完美
			2. 如果两个电容一个在偏上另一个在片外，则光电探测器连接到芯片的键合线会失去一些无法消除的噪声
		- 跨阻增益：
			- ![](assets/e8491dd9-b983-4883-8d88-c92e1ff7161e.png)
			- 探测器看进去的单端电阻![](assets/47e6f42c-ac2c-4454-ad9d-1fb3f2938a8f.png)
			- 这个电阻并不是小信号的电阻，因为带宽并没有发生变化。

>[!summary]
>就是这种方法还是会引入新的问题，不匹配等问题



- **Unbalanced Differential TIA.** ：
	- 再改进![](assets/d3915d29-9214-4794-a04a-71474cd72248.png)
		- 采用一个无穷大的 $C$ 来替换原来的 $C_R$ 将未使用的那一段短路到地，这个大的电容通过 $R_F$ 禁用交流反馈。这个方案实际上是一个单端的拓扑。
		- 在这个里面消除了 $R_F'$ 的噪声贡献，并==🔴降低了输入参考的rms噪声电流== (这里的降低应该是相对于双端的输入而言吧)
		- 由于==🔴输入电容不再平衡==，电源和基板噪声以不同的方式耦合到两个输入，导致==🔴噪声泄漏到差模中==。
	- 将单端的输入电压 $v_I$ 替换为 $v_{IP}$ 单端的输出电压  $v_O$ 替换为 $v_{ON}$  ，单端的电压放大器的增益 $A_0$ 替换为  $A_0/2 = \frac{- \Delta v_{ON}}{\Delta v_{IP}}$ 可以得到单端的互阻抗 $R_{T,se} = \frac{\Delta v_{ON}}{\Delta i_I} = (A_0/2)/[(A_0/2) + 1] \cdot R_F$     
		- ![](assets/df992739-a107-4dd6-b81e-78c0a402e9ad.png)
		- 这个的跨阻也会导致等效的带宽下降吧？？
		- 与平衡的TIA相比 ([[#^fig7-5]] )  相比，不平衡的TIA的互阻抗是平衡的两倍，并且灵敏度更好(等效的输入噪声电流的降低)
		- 缺点：对电源和衬底的噪声的抗干扰的能力较低，
		- 单端的输入阻抗为：
			- ![](assets/dac3eb7b-a860-4216-9d8b-be7a9ee17258.png)
			- 你看这个公式，因为未使用的输入交流接地会导致环路增益减半，所以我认为是不是带宽下降了。

>[!summary]
>不平衡的全差分电路：
>	1. 降低了等效的输入噪声
>	2. 电路跨阻增益提高了一倍
>	3. 但是带宽下降了一倍


- **Pseudo-Differential TIAs.** ：
	- 使用两个匹配的单端电压放大器代替差分放大器。

	- 伪差分和全差分的相同和不同之处：
		- 相同：对差模的放大的方式相同
		- 不同：差分电路的输入共模是恒定的，但是伪差分的输入共模电压取决于输入电压。==🔴就是差分电路抑制共模但是呢伪差分不抑制共模电压。==

	- 平衡伪差分![](assets/fe04b919-ec76-474b-b313-2184749985d9.png)
- 如上图就是伪差分的TIA，==🔴对称性和平衡可以良好的抑制电源和衬底的噪声，但是共模的话必须由后一级进行抑制。==

	- 不平衡伪差分![](assets/de4d9dca-96ab-4489-908c-62b2797b15c1.png)
		- 只有 $v_{ON}$ 输出波动，而另一个输出保持恒定，TIA的复制品用于产生一个直流电压，用于跟踪PVT产生的变化。
		- 优点：由于复制品TIA只提供直流电压，因此可以使用很大的 $C$ 来降低他的带宽，来抑制大部分噪声。因此这种不平衡的伪差分TIA的输入参考噪声电流接近单端的TIA，通过减低辅助TIA的偏置电流可以降低功耗。

	- 改进：图7.8电路
		- ![](assets/60ad36f8-7bad-4acd-9071-fa57157d1ee2.png)
		- 如上图，使用一个 $RC$ 低通滤波器来生成参考电压，这里只有 $v_{ON}$ 输出摆动， $v_{OP}$ 基本保持恒定并跟踪  $v_{ON}$  的平均值。
		- 优点：消除了复制的TIA，功耗更小，
		- 缺点：需要一个大的电容来保证长时间的运行0或1期间参考电压发生漂移。

>[!summary]
>1. 伪差分需要后一级来抑制共模
>2. 平衡伪差分：对称性和平衡可以良好的抑制电源和衬底的噪声
>3. 不平衡伪差分：
>	 第一种：噪声接近单端的TIA，需要大电容，PVT抑制好
>	 第二种：第一种改进，功耗更低，同样需要大电容



## 7.3 TIA with DC Input Current Control

- **Offset Control.** :
	- 限制了摆幅，也就是会导致输出的共模发生偏移导致摆幅的下降。
	- 引入自动失调控制电路：
		- ![](assets/985af82f-03e9-4225-b65a-3307956117fe.png)
		- 通过RC低通滤波器来确定失调电压，并根据差值来控制电流源 $I_{OS}$ 来控制直流失调电压。
		- 对 AOC环路的要求：
			1. 控制环路必须足够慢，也就是 RC 要足够大。可以使用浮动的那种，就是将电容接在输入的两端，那么在差模的情况下这个电容就会减小一倍。另一个办法就是利用弥勒等效。
			2. 可以使用 $g_m-C$ 积分器来代替RC
			3. 为了获得更快的响应速度，可以使用漏峰值检测器代替RC低通滤波器
			4. 也可以使用 电流舵DAC 在数字域实现
		- 将  $I_{OS}$ 接到伪差分的那一侧，这样就可以减小噪声的注入。但是共模电压会随着接收的电流的大小发生变化。可能会超出允许工作范围。

	- ![](assets/de940b48-8ddb-4e85-9702-6092a7403a0e.png)
	- 如上图：在伪差分后面接了一个放大器，然后AOC回路使用的是  $g_m-C$  积分器。由于辅助的TIA的输入电流为0，因此TIA的输入电流在减去  $I_{OS}$ 电流后也会为0。这样就可以保证输出电压如下图：
		-  ![183](assets/52b8962e-745a-426f-a300-84d6823fd56f.png)
		- 


## 7.4 TIA with Adaptive Transimpedance

- **自动增益控制：adaptive transimpedance or automatic gain control (AGC)**
	- ![](assets/b539b965-96e4-4c9c-901c-1b62ac2acf6d.png)
	- 在自适应阶段的时候，增加输入信号的摆幅的时候输出电压的摆幅维持恒定，，然后超出维持的范围的时候输出摆幅就会再次增加，直到超出范围。


- **Control Loop.** ：
	- 采用一个RC低通滤波器对输出取平均值，然后通过一个误差放大器对增益做出调整，最后达到平衡。
		要求：RC滤波器的带宽要足够的小。
	- 由于反馈控制环路的带宽很小，所以速度较慢。这就会导致来一个大的信号的时候TIA会出现短暂的饱和情况。
		- ==🔴避免由于AGC环路的带宽问题引起的短暂饱和==：
			- 可以采用两个漏峰检测器来确定信号的摆幅，这种方法可以同时对信号增加做出快速反应也可以对信号减小做出缓慢响应。

	- 控制跨阻增益的三个方法：
		1. 改变反馈电阻
		2. 从输入端分流
		3. 衰减光电检测器的电流
		
		- **Variable Feedback Resistor.**
			- ![](assets/062d0897-3fdb-4aa4-a67d-4385443a8525.png)
			- 如上图：第二种方式的线性范围更宽
				1. 通过一个在线性区的管子来控制反馈的电阻值
				2. 通过数组码控制反馈电阻值
			
		- **Dynamic Range Improvement.**
			- 


































































