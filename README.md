# 移动人体在风雨中的受雨量模型与速度效应

一个把“下雨天跑快还是走慢更淋雨”写成完整数学模型的小项目：将人体视为长方体，在均匀风雨场中利用伽利略速度变换计算迎雨表面的雨水通量，推导固定路程下的总受雨量，并分析它随人体速度的变化。仓库同时包含 Markdown 论文稿、XeLaTeX 排版稿、编译后的 PDF 和面向非专业读者的通俗解读。

> **一句话结论：并不总是越快越好。** 当沿行进方向的顺风分量超过临界值 $c^*=A/B$ 时，以 $v=c$ 的速度前进受雨量最小；否则，总受雨量随速度增加而减少。

## 仓库内容

| 文件 | 说明 |
|---|---|
| [rain.md](rain.md) | 原始论文稿，共 5 节：模型设定、单位时间受雨量、固定路程下的总受雨量、增减性分析、结论与适用范围 |
| [2026-12-17/rain.tex](2026-12-17/rain.tex) | 论文的 LaTeX 排版源文件（`ctexart`，XeLaTeX） |
| [2026-12-17/rain.pdf](2026-12-17/rain.pdf) | 编译产物，A4 共 4 页，含 22 个编号公式 |
| [2026-12-17/rain-结论-通俗版.md](2026-12-17/rain-结论-通俗版.md) | 结论的直观解释、三分法表格和一个数值例子 |
| `README.md` | 本文件 |

`rain.tex` 与 `rain.md` 内容一致，主要修正了原 Markdown 中被误解析的括号与数学定界符，并统一了公式和符号排版。

**推荐阅读顺序：** 通俗版 → 论文 PDF → `rain.tex` / `rain.md` 源文件。只想快速了解结论，可直接看下一节。

## 核心模型

取右手坐标系：$X$ 轴向右，$Y$ 轴指向人体行进方向，$Z$ 轴竖直向上。长方体人体沿 $+Y$ 方向以速度 $v$ 匀速前进，走过的路程为 $R$。雨水在地面参考系中的速度为

$$
\vec V_{\mathrm{rain,ground}}
=(V_{\mathrm{wind},x},V_{\mathrm{wind},y},-V_{\mathrm{rain}}),
$$

人体参考系中的雨水速度为

$$
\vec V_{\mathrm{rain,body}}
=(V_{\mathrm{wind},x},V_{\mathrm{wind},y}-v,-V_{\mathrm{rain}}).
$$

设雨水体积密度为 $\phi=P\times10^{-3}/H$，则单位时间受雨量为

$$
\dot W(v)=\phi\left(
V_{\mathrm{rain}}\,\mathrm{LenX}\,\mathrm{LenY}
+\lvert V_{\mathrm{wind},x}\rvert\,\mathrm{LenY}\,\mathrm{LenZ}
+\lvert V_{\mathrm{wind},y}-v\rvert\,\mathrm{LenX}\,\mathrm{LenZ}
\right).
$$

走完全程所需时间为 $t(v)=R/v$，所以固定路程下的总受雨量为

$$
\Psi(v)=\dot W(v)\frac{R}{v}
=K\left(\frac{A}{v}+B\frac{\lvert c-v\rvert}{v}\right),\qquad v>0,
$$

其中

$$
K=\frac{P\times10^{-3}}{H}R,\qquad
A=V_{\mathrm{rain}}\,\mathrm{LenX}\,\mathrm{LenY}
+\lvert V_{\mathrm{wind},x}\rvert\,\mathrm{LenY}\,\mathrm{LenZ},
$$

$$
B=\mathrm{LenX}\,\mathrm{LenZ},\qquad c=V_{\mathrm{wind},y}.
$$

这里 $c$ 是沿行进方向的顺风分量，$B$ 是人体正面（法向沿行进方向）的截面积，$A$ 是“垂直落雨 + 横风”形成的通量项。在 $P,H,R>0$、各边长为正且 $V_{\mathrm{rain}}>0$ 时，$K,A,B>0$。

## 结论速览

总受雨量随速度的变化由 $c$ 与临界值 $c^*=A/B$ 的关系决定：

| 条件 | 受雨量随速度 $v$ 的变化 | 最优选择 |
|---|---|---|
| $c<c^*$ | 在全部 $v>0$ 上严格递减，极限为 $KB$ | 越快越好 |
| $c=c^*$ | $v<c$ 时递减；$v\ge c$ 时为常数 $KB$ | 所有 $v\ge c$ 同样优 |
| $c>c^*$ | $v<c$ 时递减；$v>c$ 时递增 | $v=c$，最小值为 $KA/c$ |

由于 $A,B>0$，临界值总为正。把 $A/B$ 展开可得

$$
c^*=\frac{A}{B}
=\frac{V_{\mathrm{rain}}\,\mathrm{LenY}}{\mathrm{LenZ}}
+\frac{\lvert V_{\mathrm{wind},x}\rvert\,\mathrm{LenY}}{\mathrm{LenX}}.
$$

因此，$c<c^*$ 同时覆盖了逆风（$c\le0$）和顺风较弱的情形；只有顺风分量大于 $c^*$ 时，才会出现“和风同速时淋得最少”的反直觉结果。

一个具体例子：取身高 $1.7\,\mathrm{m}$、宽 $0.5\,\mathrm{m}$、厚 $0.3\,\mathrm{m}$，雨速 $6\,\mathrm{m/s}$，无横风。由上式可得临界顺风约 $1.06\,\mathrm{m/s}$（约 $3.8\,\mathrm{km/h}$）。

- 顺风 $2\,\mathrm{m/s}$ 时，最佳速度为 $2\,\mathrm{m/s}$；若跑 $4\,\mathrm{m/s}$，以 $\Psi/K$ 计，受雨量由 $0.45$ 增至 $0.65$，约多 $44\%$。
- 顺风仅 $0.5\,\mathrm{m/s}$ 时，仍属于 $c<c^*$，越快越好。

## 模型假设与适用范围

推导依赖以下假设：

- 人体简化为固定姿态的长方体，尺寸、速度和风速在行进过程中恒定；
- 雨水在空间中均匀分布，忽略雨滴反弹、飞溅、相互遮挡和人体姿态变化；
- 只计入顶面与四个侧面，底面不计受雨；雨水接触表面即计入受雨量，不考虑衣物吸水、附着效率等因素；
- 雨水体积密度采用给定的 $\phi=P\times10^{-3}/H$ 表达式，其中 $P$ 与 $H$ 的定义和单位须保证右侧无量纲。

因此，上述结论是模型内的数学结果。现实中的体型、姿态、雨滴粒径、遮挡、风场变化和衣物吸水都会改变定量结果；“某个速度最不淋雨”是否成立，需要结合具体条件判断。

## 编译 LaTeX 论文

需要安装 TeX Live（含 `ctex` 宏包）和 Windows 中文字体（宋体、黑体）。在仓库根目录执行：

```powershell
cd 2026-12-17
xelatex rain.tex
xelatex rain.tex
```

连续编译两次以生成稳定的书签和页码。`rain.pdf` 已随仓库提供，可直接查看；如需重新生成，按上述命令即可。源文件开头已用魔法注释指定 `xelatex` 和 UTF-8 编码。

排版使用 `ctexart` 文档类，A4 纸、12pt 正文、1.5 倍行距、2.8 cm 左右页边距，中文标题使用黑体。原论文稿未提供作者和日期，因此排版稿中没有额外添加这两项信息。若在非 Windows 系统上编译，需要将 `rain.tex` 中的 `fontset=windows` 改为系统可用的字库选项（如 `fontset=fandol` 或对应平台的字库集）。

## 项目缘起

本项目源于一个日常问题：下雨天跑快一点还是走慢一点，淋到的雨更少？项目最初用于检验 GPT（免费订阅）对这道问题的推理、建模与写作能力，后续补充了 LaTeX 排版稿、编译 PDF 以及面向非专业读者的通俗解读。
