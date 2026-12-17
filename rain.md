# 移动人体在风雨中的受雨量模型与速度效应

## 摘要

本文将人体简化为沿直线路径平移的长方体，在均匀风雨场中建立其受雨量模型，并分析固定路程下总受雨量对人体速度的依赖关系。通过计算人体参考系中雨水速度在各迎雨表面法向上的通量，得到单位时间接触雨水体积；再以路程除以速度表示受雨时间，得到总受雨量关于人体速度的分段函数。分析表明，若风在行进方向上的分量不为正，模型预测总受雨量随人体速度增加而减少。若该风分量为正，受雨量在人体速度低于该分量时递减；超过该分量后，增减方向由雨水垂直通量及横风通量合成项与迎风侧面积之比决定。

**关键词：** 雨水通量；相对速度；长方体模型；微积分；受雨量

## 1. 模型设定

建立右手坐标系：$X$ 轴向右，$Y$ 轴指向人体前进方向，$Z$ 轴竖直向上。人体以长方体表示，其尺寸分别为 $LenX$、$LenY$、$LenZ$。人体以恒定速度

\[
\vec V_{\mathrm{human}}=(0,v,0),\qquad v=V_{\mathrm{human}}>0,
\]

沿 $+Y$ 方向行进，所走路程为 $R$。雨水在地面参考系中的速度为

\[
\vec V_{\mathrm{rain,ground}}
=(V_{\mathrm{wind},x},V_{\mathrm{wind},y},-V_{\mathrm{rain}}),
\]

其中 $V_{\mathrm{wind},x}$ 与 $V_{\mathrm{wind},y}$ 是风在水平面内的速度分量，$V_{\mathrm{rain}}>0$ 是雨水竖直向下的速度大小。由伽利略速度变换，人体参考系中雨水速度为

\[
\vec V_{\mathrm{rain,body}}
=\vec V_{\mathrm{rain,ground}}-\vec V_{\mathrm{human}}
=(V_{\mathrm{wind},x},V_{\mathrm{wind},y}-v,-V_{\mathrm{rain}}).
\]

设空气中雨水体积密度为 \(\phi\)，即单位空气体积中所含雨水体积。采用

\[
\phi=\frac{P\times10^{-3}}{H}
\]

作为体积密度的给定表达式，其中 $P$ 与 $H$ 的具体物理定义和单位须保证右侧无量纲。假设雨水均匀分布，人体尺寸、速度和风速恒定；雨水与长方体表面接触后即计入受雨量；忽略雨滴反弹、飞溅、遮挡、人体姿态变化及底面受雨。

## 2. 单位时间受雨量

雨水体积通量等于体积密度乘以雨水相对于表面的法向速度。顶面面积为 (LenX\,LenY)，对应的入射法向速度为 (V_{\mathrm{rain}})，故

\[
\dot W_{\mathrm{top}}
=\phi V_{\mathrm{rain}}LenX\,LenY.
\]

两块法向沿 (X) 轴的侧面面积均为 (LenY\,LenZ)。风在 (X) 方向的速度无论正负，均有一侧成为迎风面，因而这两侧的总通量为

\[
\dot W_X
=\phi\lvert V_{\mathrm{wind},x}\rvert LenY\,LenZ.
\]

两块法向沿 (Y) 轴的侧面面积均为 (LenX\,LenZ)。人体参考系中雨水的 (Y) 向速度为 (V_{\mathrm{wind},y}-v)，故两侧的总通量为

\[
\dot W_Y
=\phi\lvert V_{\mathrm{wind},y}-v\rvert LenX\,LenZ.
\]

于是总受雨速率为

\[
\dot W(v)=\phi\left(
V_{\mathrm{rain}}LenX\,LenY
+\lvert V_{\mathrm{wind},x}\rvert LenY\,LenZ
+\lvert V_{\mathrm{wind},y}-v\rvert LenX\,LenZ
\right).
\]

代入 \(\phi=P\times10^{-3}/H\)，可得

\[
\dot W(v)=\frac{P\times10^{-3}}{H}\left(
V_{\mathrm{rain}}LenX\,LenY
+\lvert V_{\mathrm{wind},x}\rvert LenY\,LenZ
+\lvert V_{\mathrm{wind},y}-v\rvert LenX\,LenZ
\right).
\]

## 3. 固定路程下的总受雨量

在恒定速度 (v) 下，走完路程 (R) 所需时间为

\[
t(v)=\frac{R}{v}.
\]

总受雨量是受雨速率对时间的积分，而不是受雨速率本身对时间的积分：

\[
\Psi(v)=\int_0^{t(v)}\dot W(v)\,dt=\dot W(v)\frac{R}{v}.
\]

因此

\[
\Psi(v)=\frac{P\times10^{-3}}{H}\frac{R}{v}\left[
V_{\mathrm{rain}}LenX\,LenY
+\lvert V_{\mathrm{wind},x}\rvert LenY\,LenZ
+\lvert V_{\mathrm{wind},y}-v\rvert LenX\,LenZ
\right].
\]

为简化增减性分析，定义

\[
K=\frac{P\times10^{-3}}{H}R,\qquad
A=V_{\mathrm{rain}}LenX\,LenY+\lvert V_{\mathrm{wind},x}\rvert LenY\,LenZ,
\]

\[
B=LenX\,LenZ,\qquad c=V_{\mathrm{wind},y}.
\]

在 (P,H,R>0)、各边长为正且 (V_{\mathrm{rain}}>0) 时，(K,A,B>0)。总受雨量可写为

\[
\boxed{\Psi(v)=K\left(\frac{A}{v}+B\frac{\lvert c-v\rvert}{v}\right)},\qquad v>0.
\]

## 4. 增减性分析

### 4.1 $c\le 0$

由于 $v>0\ge c$，有 \(\lvert c-v\rvert=v-c\)。因此

\[
\Psi(v)=K\left[B+\frac{A-Bc}{v}\right],
\]

\[
\Psi'(v)=-K\frac{A-Bc}{v^2}.
\]

因 $A>0$、$B>0$、$c\le0$，所以 $A-Bc>0$，从而

\[
\Psi'(v)<0.
\]

故当行进方向上的风速分量非正时，总受雨量随人体速度增加而严格减少。

### 4.2 $c>0$

此时绝对值项在 $v=c$ 处改变符号。分段写为

\[
\Psi(v)=
\begin{cases}
K\left[\dfrac{A+Bc}{v}-B\right], & 0<v<c,\\[6pt]
K\left[B+\dfrac{A-Bc}{v}\right], & v\ge c.
\end{cases}
\]

在 $0<v<c$ 时，

\[
\Psi'(v)=-K\frac{A+Bc}{v^2}<0,
\]

故受雨量严格递减。在 $v>c$ 时，

\[
\Psi'(v)=-K\frac{A-Bc}{v^2}.
\]

因此，$v>c$ 区间的增减性由 $A-Bc$ 的符号决定：

1. 若 $A<Bc$，则 \(\Psi'(v)>0\)，受雨量递增。结合 $0<v<c$ 的递减性，
   \[
   v_{\min}=c=V_{\mathrm{wind},y}
   \]
   是全局最小点，且
   \[
   \Psi_{\min}=\Psi(c)=K\frac{A}{c}.
   \]
2. 若 $A=Bc$，则 $v>c$ 时 \(\Psi'(v)=0\)，函数在 $v\ge c$ 上为常数，所有 $v\ge c$ 均达到最小值 \(\Psi=KB\)。
3. 若 $A>Bc$，则 $v>c$ 时 \(\Psi'(v)<0\)，受雨量在全部 $v>0$ 区间严格递减，并从左侧连续通过 $v=c$。当 $v\to\infty$ 时，\(\Psi(v)\to KB\)。

在 $v=c$ 处，函数连续，左右导数一般不相等；该处对应人体与雨水在人体参考系中的 $Y$ 向相对速度为零。

## 5. 结论与适用范围

在上述长方体、均匀雨水体积密度及恒定速度假设下，固定路程的总受雨量由“垂直落雨与横风形成的通量项”以及“人体和沿程风的相对速度项”共同决定。若沿程风分量 $c\le0$，跑得越快，总受雨量越少。若 $c>0$，受雨量在 $v<c$ 时减少；超过 $c$ 后，若 $A<Bc$ 则转为增加并在 $v=c$ 处达到最小，若 $A=Bc$ 则达到平台，若 $A>Bc$ 则继续减少。

该结论是模型内的数学结果。它依赖于雨水体积密度均匀、速度恒定、人体为固定姿态长方体、所有侧面均计入接触雨水且忽略雨水附着效率等假设。实际人体的形状、姿态、雨滴粒径、遮挡与风场变化均可能改变定量结果。
