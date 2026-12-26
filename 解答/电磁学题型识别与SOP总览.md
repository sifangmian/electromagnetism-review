# 电磁学课程全章题型识别与 SOP 总览（三步法解题手册）

> **方法论**：拿到任何一道电磁学题，严格按 **「1. 识别题目（找关键词、定物理模型与对称性、列已知与目标）→ 2. 找到对应题目的 SOP（匹配标准流程与避坑口诀）→ 3. 解答（选定正方向/参考点、代入公式、核查单位与边界条件、检验量纲与极限）」** 三步推进，可将考场解题从“临场摸索”转化为“稳定流水线”。

---

## 一、全书分章解答直达索引

| 章节 | 对应教材 PDF | 三步法解答文档 | 题号范围 | 题数 | SOP 数量 | 核心符号/规则提示 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| 第 1 章 静电场 | [第一章.pdf](../教材/第一章.pdf) | [第1章_静电场习题答案.md](第1章_静电场习题答案.md) | `1-1` – `1-56` | 56 | 10 | 电荷密度用 $\lambda_{\mathrm{e}},\sigma_{\mathrm{e}},\rho_{\mathrm{e}}$；电势 $\varphi$（电势差 $U_{AB}=\varphi_A-\varphi_B$），梯度 $\boldsymbol{E}=-\nabla\varphi$；注 `1-43`、`1-53` 印误与 `1-56` 读图 |
| 第 2 章 静电场中的导体和电介质 | [第二章.pdf](../教材/第二章.pdf) | [第2章_静电场中的导体和电介质习题答案.md](第2章_静电场中的导体和电介质习题答案.md) | `2-1` – `2-49` | 49 | 10 | 自由/束缚电荷 $q_0/q'$、$\boldsymbol{D}=\varepsilon_0\boldsymbol{E}+\boldsymbol{P}$、$\varepsilon_{\mathrm{r}}=1+\chi_{\mathrm{e}}$；插板先判恒 $Q$ 还是恒 $U$；注 `2-25`、`2-44` 图文勘误 |
| 第 3 章 恒定磁场 | [第三章.pdf](../教材/第三章.pdf) | [第3章_恒定磁场习题答案.md](第3章_恒定磁场习题答案.md) | `3-1` – `3-35` | 35 | 9 | 毕奥-萨伐尔定律、$\boldsymbol{B}$ 方向用右手螺旋定则，安培力 $\mathrm{d}\boldsymbol{F}=I\mathrm{d}\boldsymbol{l}\times\boldsymbol{B}$，洛伦兹力 $\boldsymbol{f}=q\boldsymbol{v}\times\boldsymbol{B}$；已恢复特殊字体 `3` 的真实题号 |
| 第 4 章 恒定磁场中的磁介质 | [第四章.pdf](../教材/第四章.pdf) | [第4章_恒定磁场中的磁介质习题答案.md](第4章_恒定磁场中的磁介质习题答案.md) | `4-1` – `4-15` | 15 | 6 | $\boldsymbol{H}=\boldsymbol{B}/\mu_0-\boldsymbol{M}$、$\boldsymbol{J}'=\boldsymbol{M}\times\boldsymbol{e}_{\mathrm{n}}$、$\mu_{\mathrm{r}}=1+\chi_{\mathrm{m}}$；区分绝对 $\mu$（`4-3`）与相对 $\mu_{\mathrm{r}}$（`4-10`）；注 `4-1`、`4-8`、`4-14` 异常 |
| 第 5 章 电磁感应 | [第五章.pdf](../教材/第五章.pdf) | [第5章_电磁感应习题答案.md](第5章_电磁感应习题答案.md) | `5-1` – `5-21` | 21 | 7 | 区分单匝磁通 $\Phi$ 与全磁链 $\Psi=N\Phi$；动生 $\int(\boldsymbol{v}\times\boldsymbol{B})\cdot\mathrm{d}\boldsymbol{l}$ 与感生负号（左手螺旋）；磁能密度 $w_{\mathrm{m}}=\frac{1}{2}\boldsymbol{B}\cdot\boldsymbol{H}$ |
| 第 6 章 恒定电路与交流电路 | [第六章.pdf](../教材/第六章.pdf) | [第6章_恒定电路与交流电路习题答案.md](第6章_恒定电路与交流电路习题答案.md) | `6-1` – `6-38` | 38 | 8 | 区分交流峰值 $U_m,I_m$ 与有效值 $U,I$；感性 $\varphi>0$ 超前、容性 $\varphi<0$ 滞后；谐振 $\omega_0=1/\sqrt{LC}$；注 `6-4`、`6-7`、`6-17`、`6-28/29` 勘误 |
| 第 7 章 麦克斯韦电磁理论和电磁波 | [第七章.pdf](../教材/第七章.pdf) | [第7章_麦克斯韦电磁理论和电磁波习题答案.md](第7章_麦克斯韦电磁理论和电磁波习题答案.md) | `7-1` – `7-6` | 6 | 5 | 教材玻印亭矢量记作 **$\boldsymbol{Y}=\boldsymbol{E}\times\boldsymbol{H}$**（他书常记 $\boldsymbol{S}$）；位移电流 $\boldsymbol{J}_{\mathrm{d}}=\frac{\partial\boldsymbol{D}}{\partial t}$；`7-5` 指定 $1\ \mathrm{cal}=4.19\ \mathrm{J}$ |
| **合计** | **7 份 PDF（302 页）** | **7 份分章详解** | **全覆盖（零漏题）** | **220** | **55** | **全部数值与符号推导均经 Python 独立验算** |

---

## 二、考场一眼识别题型总表（跨章快速定位）

| 看到题目里的关键词 / 物理情景 | 所属章节 | 调用 SOP | 一句话核心口诀 |
| :--- | :--- | :--- | :--- |
| “点电荷平衡”“电荷连线/三角形/正方形静电力”“电荷转移后力变化” | 第 1 章 静电场 | [静电场 `SOP-1`](第1章_静电场习题答案.md#sop-1点电荷系库仑力与静电平衡) | 逐对写矢量力做分量叠加；平衡列 $\sum F_x=0,\sum F_y=0$ 并查稳定度 |
| “电偶极子”“电四极子”“远场 $x\gg l$”“外场中受力/力矩” | 第 1 章 静电场 | [静电场 `SOP-2`](第1章_静电场习题答案.md#sop-2电偶极子电四极子远场与受力力矩) | 偶极子远场 $\propto r^{-3}$、四极子 $\propto r^{-4}$；力矩 $\boldsymbol{p}_{\mathrm{e}}\times\boldsymbol{E}$、受力 $(\boldsymbol{p}_{\mathrm{e}}\cdot\nabla)\boldsymbol{E}$ |
| “有限长直棒”“圆弧”“带电圆环/圆盘”“非均匀线/面电荷求 $\boldsymbol{E}$” | 第 1 章 静电场 | [静电场 `SOP-3`](第1章_静电场习题答案.md#sop-3连续带电体场强微元积分与对称性消元) | 建系取微元 $\mathrm{d}q$，先用对称性消分量再统一换角或坐标变量积分 |
| “电通量 $\Phi_{\mathrm{e}}$”“球面/柱面/立方体穿出通量”“反求封闭面内净电荷” | 第 1 章 静电场 | [静电场 `SOP-4`](第1章_静电场习题答案.md#sop-4电通量计算与闭合曲面净电荷反演) | 开口面拆解或补盖用高斯；闭合面直接 $\Phi_{\mathrm{e}}=\sum q_{\text{内}}/\varepsilon_0$ |
| “均匀/径向非均匀球体”“球壳”“无限长圆柱面/体求场强分段” | 第 1 章 静电场 | [静电场 `SOP-5`](第1章_静电场习题答案.md#sop-5高斯定理求球对称与轴对称场强分布) | 判对称选同心球/同轴柱高斯面，按半径分区算 $q_{\text{内}}=\int\rho_{\mathrm{e}}\mathrm{d}V$ |
| “无限大带电板”“平行板组”“pn 结”“球/柱挖空腔求场强” | 第 1 章 静电场 | [静电场 `SOP-6`](第1章_静电场习题答案.md#sop-6无限大平面厚板pn-结与挖补叠加) | 平面叠加各区 $\pm\frac{\sigma_{\mathrm{e}}}{2\varepsilon_0}$；挖空腔用“整块 $+$ 负电荷空腔”矢量相加 |
| “由已知 $E(r)$ 求电势”“球体/圆柱体/pn 结电势分布与电势差” | 第 1 章 静电场 | [静电场 `SOP-7`](第1章_静电场习题答案.md#sop-7由已知场强线积分求电势分布与电势差) | 由参考点逆积分 $\varphi(P)=\int_P^{P_0}\boldsymbol{E}\cdot\mathrm{d}\boldsymbol{l}$，跨界由内向外保证连续 |
| “有限棒/圆环/半球面/半圆弧电势”“电离能与两点电势差” | 第 1 章 静电场 | [静电场 `SOP-8`](第1章_静电场习题答案.md#sop-8电势叠加法与对称补全技巧求电势) | 标量直接相加 $\varphi=\int\frac{\mathrm{d}q}{4\pi\varepsilon_0 r}$；等距几何直接提公共 $1/r$ |
| “沿路径移动电荷做功”“$\alpha$ 粒子核散射最近距”“电荷系总势能” | 第 1 章 静电场 | [静电场 `SOP-9`](第1章_静电场习题答案.md#sop-9静电势能做功与能量守恒动力学) | 做功只看始末 $A_{ab}=q(\varphi_a-\varphi_b)$；最近距用动能全转势能 $E_{k0}=W_{\mathrm{e}}$ |
| “用电势梯度法求 $\boldsymbol{E}$”“给定 $\varphi\text{--}x$ 折线/曲线求 $E_x$” | 第 1 章 静电场 | [静电场 `SOP-10`](第1章_静电场习题答案.md#sop-10电势梯度法与-varphitext--x-图像反求场强) | $E_x=-\frac{\mathrm{d}\varphi}{\mathrm{d}x}$（负斜率！），折点斜率跳变对应理想面电荷 $\sigma_{\mathrm{e}}=\varepsilon_0(E_+-E_-)$ |
| “同心导体球/球壳”“内外表面电荷分布”“某层接地或导线连接” | 第 2 章 导体与介质 | [第2章 `SOP-1`](第2章_静电场中的导体和电介质习题答案.md#sop-1同心球球壳导体系统静电平衡与接地计算) | 由内向外高斯推各表面电荷；接地即 $\varphi=0$（不等于 $q=0$！），连线即等势 |
| “三块/多块平行大导体板”“两板相接/接地求各板面电荷密度” | 第 2 章 导体与介质 | [第2章 `SOP-2`](第2章_静电场中的导体和电介质习题答案.md#sop-2平行导体板组静电平衡与六面电荷方程组) | 最外两面等荷、相邻两面等量异号，配各板电荷守恒与等势/接地条件 |
| “空腔内外点电荷感应”“静电屏蔽”“导体表面电荷元受力/电压力” | 第 2 章 导体与介质 | [第2章 `SOP-3`](第2章_静电场中的导体和电介质习题答案.md#sop-3静电屏蔽外部点电荷感应与表面电荷元受力) | 腔内源不影响外场、外源不影响腔内场；表面电压力 $p=\frac{\sigma_0^2}{2\varepsilon_0}$ 永指向外 |
| “极化强度 $\boldsymbol{P}$”“分子偶极矩”“介质板/球/细棒退极化场” | 第 2 章 导体与介质 | [第2章 `SOP-4`](第2章_静电场中的导体和电介质习题答案.md#sop-4分子电偶极矩模型与退极化场自洽求解) | 束缚面密度 $\sigma'=\boldsymbol{P}\cdot\boldsymbol{e}_{\mathrm{n}}$；内部总场 $\boldsymbol{E}=\boldsymbol{E}_0+\boldsymbol{E}'$ 与 $\boldsymbol{P}=\varepsilon_0\chi_{\mathrm{e}}\boldsymbol{E}$ 联立 |
| “充介质同心球/同轴柱”“球对称非均匀 $\varepsilon_{\mathrm{r}}(r)$”“串联多层介质” | 第 2 章 导体与介质 | [第2章 `SOP-5`](第2章_静电场中的导体和电介质习题答案.md#sop-5有电介质时的高斯定理与串联球对称介质分布) | 自由电荷用 $\oint\boldsymbol{D}\cdot\mathrm{d}\boldsymbol{S}=q_0$ 先定 $\boldsymbol{D}$，再 $\boldsymbol{E}=\boldsymbol{D}/(\varepsilon_0\varepsilon_{\mathrm{r}})$ 与 $\boldsymbol{P}=\boldsymbol{D}-\varepsilon_0\boldsymbol{E}$ |
| “板间垂直分层/并排介质”“界面两侧 $\boldsymbol{D},\boldsymbol{E}$ 与极化电荷关系” | 第 2 章 导体与介质 | [第2章 `SOP-6`](第2章_静电场中的导体和电介质习题答案.md#sop-6并联分层介质边界条件与等势电荷分配) | 切向连续 $E_{1t}=E_{2t}$、法向无自由荷 $D_{1n}=D_{2n}$；并行板按 $\varepsilon_{\mathrm{r}}$ 分自由电荷 |
| “介质击穿场强”“双层介质耐压”“最优半径比 $R_2/R_1$” | 第 2 章 导体与介质 | [第2章 `SOP-7`](第2章_静电场中的导体和电介质习题答案.md#sop-7耐压击穿条件与电极几何优化) | 逐层算临界电压 $U_i$ 并取最小值（木桶短板）；同轴柱最优 $R_1=R_2/e$ |
| “倾斜平板/楔形/同轴/双球电容”“微元串并联积分求 $C$” | 第 2 章 导体与介质 | [第2章 `SOP-8`](第2章_静电场中的导体和电介质习题答案.md#sop-8典型微元积分与等效法电容计算) | 定义法 $C=Q/U$；板间微倾斜用并联条带积分，分层先判等势(并联)或同通量(串联) |
| “电容器串并联/桥式/开关网络”“耐压上限”“重连热量损失” | 第 2 章 导体与介质 | [第2章 `SOP-9`](第2章_静电场中的导体和电介质习题答案.md#sop-9电容器组串并联等效耐压与重连能量损失) | 串联分压 $\propto 1/C$ 取最小耐压；重连总电荷守恒、损失能量 $\Delta W=W_{\text{初}}-W_{\text{末}}$ |
| “点电荷组互能”“经典电子半径”“介质板拉出做功/受吸引静电力” | 第 2 章 导体与介质 | [第2章 `SOP-10`](第2章_静电场中的导体和电介质习题答案.md#sop-10静电能互能自能场能积分与插入介质导体功能分析) | 连续体用 $W_{\mathrm{e}}=\frac{1}{2}\int\boldsymbol{D}\cdot\boldsymbol{E}\mathrm{d}V$；虚功求力恒 $Q$ 取 $-\frac{\partial W}{\partial x}$、恒 $U$ 取 $+\frac{\partial W}{\partial x}$ |
| “电流密度 $\boldsymbol{J}$”“自由电子漂移速度 $v_{\mathrm{d}}$”“电荷密度与电流关系” | 第 3 章 恒定磁场 | [第3章 `SOP-1`](第3章_恒定磁场习题答案.md#sop-1恒定电流宏观量与微观漂移速度互求) | 牢记 $I=\int\boldsymbol{J}\cdot\mathrm{d}\boldsymbol{S}$ 与微观 $J=nqv_{\mathrm{d}}$，注意单位面积换算 |
| “折线/有限长直导线/正方形/三角形/圆弧拼合求某点 $\boldsymbol{B}$” | 第 3 章 恒定磁场 | [第3章 `SOP-2`](第3章_恒定磁场习题答案.md#sop-2分段直导线与圆弧的毕奥-萨伐尔叠加) | 线段 $B=\frac{\mu_0 I}{4\pi d}(\cos\theta_1-\cos\theta_2)$、圆弧 $\frac{\mu_0 I\alpha}{4\pi R}$；延长线贡献 0 |
| “带状薄板/扁平矩形螺线管/多层厚螺线管/圆锥螺旋线求 $\boldsymbol{B}$” | 第 3 章 恒定磁场 | [第3章 `SOP-3`](第3章_恒定磁场习题答案.md#sop-3连续电流分布微元积分求磁场) | 拆成无限长细丝或薄圆环/薄螺线管，确定微元 $\mathrm{d}I$ 再矢量积分 |
| “匀速旋转带电圆环/圆盘/球壳/无限长圆筒求 $\boldsymbol{B}$ 与磁矩” | 第 3 章 恒定磁场 | [第3章 `SOP-4`](第3章_恒定磁场习题答案.md#sop-4旋转带电体的等效电流磁场与磁矩) | 等效环流 $\mathrm{d}I=\frac{\omega}{2\pi}\mathrm{d}q=\sigma\frac{\omega r}{2\pi}\mathrm{d}l$，先定 $\mathrm{d}I$ 再代圆环结论 |
| “同轴电缆”“非均匀电流圆柱”“挖空偏心圆柱求磁场”“安培环路判析” | 第 3 章 恒定磁场 | [第3章 `SOP-5`](第3章_恒定磁场习题答案.md#sop-5安培环路定理挖空补偿叠加与环路辨析) | 轴对称用 $\oint\boldsymbol{B}\cdot\mathrm{d}\boldsymbol{l}=\mu_0\sum I_{\text{内}}$；偏心空腔用正反同密度 $\boldsymbol{J}$ 矢量叠加 |
| “两平行线间/圆柱导体切面矩形磁通量 $\Phi$”“封闭曲面磁通” | 第 3 章 恒定磁场 | [第3章 `SOP-6`](第3章_恒定磁场习题答案.md#sop-6磁通量积分与磁场高斯定理) | 拆分区间 $\int B(r)l\mathrm{d}r$ 注意方向正负抵消；闭合面 $\oint\boldsymbol{B}\cdot\mathrm{d}\boldsymbol{S}=0$ |
| “载流线框/半圆弧受安培力”“载流片磁力矩”“瞬时电流推杆冲量” | 第 3 章 恒定磁场 | [第3章 `SOP-7`](第3章_恒定磁场习题答案.md#sop-7安培力磁压力磁力矩与动量冲量法) | 匀强场任意平面闭合线圈合力为 0；力矩 $\boldsymbol{M}=\boldsymbol{m}\times\boldsymbol{B}$；脉冲力用 $I\Delta t=q$ |
| “带电粒子垂直/斜射入匀强磁场”“螺旋线周期螺距”“回旋加速器” | 第 3 章 恒定磁场 | [第3章 `SOP-8`](第3章_恒定磁场习题答案.md#sop-8带电粒子在匀强磁场中的运动与加速器) | 半径 $r=\frac{mv_\perp}{qB}=\frac{p}{qB}$、周期 $T=\frac{2\pi m}{qB}$、螺距 $h=v_\parallel T$ |
| “霍尔电压 $U_{\mathrm{H}}$”“载流子浓度 $n$/类型/迁移率反求”“板面电势高低” | 第 3 章 恒定磁场 | [第3章 `SOP-9`](第3章_恒定磁场习题答案.md#sop-9霍尔效应参数反演与极性判别) | $U_{\mathrm{H}}=\frac{IB}{nqd}=R_{\mathrm{H}}\frac{IB}{d}$；电子与空穴所受洛伦兹力偏转同侧但极性相反 |
| “均匀磁化磁棒/空腔/半球壳求 $\boldsymbol{B},\boldsymbol{H}$ 与磁化面电流 $\boldsymbol{J}'$” | 第 4 章 磁介质 | [第4章 `SOP-1`](第4章_恒定磁场中的磁介质习题答案.md#sop-1磁化强度磁化电流分布与叠加法求场) | $\boldsymbol{J}'=\boldsymbol{M}\times\boldsymbol{e}_{\mathrm{n}}$（内凹腔法线指向腔内）；无自由电流仍需计退磁场 |
| “包磁介质同轴电缆/长直导线/螺绕环求 $\boldsymbol{H},\boldsymbol{B},\boldsymbol{J}',\boldsymbol{J}_{\mathrm{m}}$” | 第 4 章 磁介质 | [第4章 `SOP-2`](第4章_恒定磁场中的磁介质习题答案.md#sop-2有介质时-boldsymbolh-的安培环路定理与磁化电流体面密度) | 先 $\oint\boldsymbol{H}\cdot\mathrm{d}\boldsymbol{l}=\sum I_{0\text{内}}$，再 $\boldsymbol{B}=\mu_0\mu_{\mathrm{r}}\boldsymbol{H}$ 与 $\boldsymbol{M}=\chi_{\mathrm{m}}\boldsymbol{H}$ |
| “封闭铁环通电流与磁通”“由 $B\text{--}H$ 磁化曲线查 $NI$ 和 $\mu$” | 第 4 章 磁介质 | [第4章 `SOP-3`](第4章_恒定磁场中的磁介质习题答案.md#sop-3封闭磁环参数与铁磁质-btext--h-磁化曲线计算) | $B=\Phi/S$、$H=NI/l$，由曲线读数算 $\mu=B/H$、$\chi_{\mathrm{m}}=\mu_{\mathrm{r}}-1$ |
| “原子电子在强磁场中附加角速度 $\Delta\omega$ 与轨道磁矩变化 $\Delta m$” | 第 4 章 磁介质 | [第4章 `SOP-4`](第4章_恒定磁场中的磁介质习题答案.md#sop-4拉莫尔抗磁效应轨道磁矩变化) | $\Delta\boldsymbol{m}=-\frac{e^2 r^2}{4m_{\mathrm{e}}}\boldsymbol{B}$ 恒反向于 $\boldsymbol{B}$（抗磁性普遍起源） |
| “抗磁质小球在圆线圈轴线受力”“永磁棒在磁场中受力矩” | 第 4 章 磁介质 | [第4章 `SOP-5`](第4章_恒定磁场中的磁介质习题答案.md#sop-5磁偶极子非均匀场受力与磁力矩) | 小球磁矩 $m=\chi_{\mathrm{m}}V B/\mu_0$，轴线受力 $F_x=m\frac{\mathrm{d}B}{\mathrm{d}x}$（抗磁质被推向弱场） |
| “带空气隙铁环求安匝数 $NI$ 或 $\mu_{\mathrm{r}}$”“磁势计测磁势降落” | 第 4 章 磁介质 | [第4章 `SOP-6`](第4章_恒定磁场中的磁介质习题答案.md#sop-6带气隙磁路定理与磁势计测量) | $NI=B\left(\frac{l_{\text{铁}}}{\mu_0\mu_{\mathrm{r}}}+\frac{l_{\text{气}}}{\mu_0}\right)$；极小气隙磁阻亦极大，切勿漏掉 |
| “闭合线圈在时变场/转动中求 $\mathcal{E}(t)$ 与感应电荷 $q$” | 第 5 章 电磁感应 | [第5章 `SOP-1`](第5章_电磁感应习题答案.md#sop-1法拉第定律与磁通链求感生交变电动势) | $\mathcal{E}=-N\frac{\mathrm{d}\Phi}{\mathrm{d}t}=-\frac{\mathrm{d}\Psi}{\mathrm{d}t}$；迁移电量 $q=\frac{N|\Delta\Phi|}{R}$ 与过程快慢无关 |
| “直杆/矩形框平动切割匀强或非匀强场（如长直导线旁）” | 第 5 章 电磁感应 | [第5章 `SOP-2`](第5章_电磁感应习题答案.md#sop-2平动导体与线框的动生电动势含非均匀场) | 逐段积分 $\mathcal{E}=\int(\boldsymbol{v}\times\boldsymbol{B})\cdot\mathrm{d}\boldsymbol{l}$，非均匀场必保留 $B(r)$ 再积分 |
| “金属棒绕轴转动/金属盘/矩形框在磁场中匀速转动” | 第 5 章 电磁感应 | [第5章 `SOP-3`](第5章_电磁感应习题答案.md#sop-3转动导体棒与转动线圈的动生电动势) | 线元速度 $v=\omega r$，$\mathcal{E}=\frac{1}{2}B\omega(r_2^2-r_1^2)$；判正负极用 $\boldsymbol{v}\times\boldsymbol{B}$ 指向高电势 |
| “线框边平动/转动同时磁场 $B(t)$ 随时间变化” | 第 5 章 电磁感应 | [第5章 `SOP-4`](第5章_电磁感应习题答案.md#sop-4动生与感生并存的复合感应电动势) | 统一用全导数 $-\frac{\mathrm{d}}{\mathrm{d}t}\int\boldsymbol{B}(t)\cdot\mathrm{d}\boldsymbol{S}$，或分算动生+感生再代数相加 |
| “圆形区域 $\frac{\mathrm{d}B}{\mathrm{d}t}$ 变化求感生电场 $E_{\mathrm{i}}$ 与直弦导线电动势” | 第 5 章 电磁感应 | [第5章 `SOP-5`](第5章_电磁感应习题答案.md#sop-5轴对称变化磁场的感生电场与非闭合导线感生电动势) | 先求 $E_{\mathrm{i}}(r)$（内 $\propto r$ 外 $\propto 1/r$），非闭合段补辅助径向线围三角形算 $\mathcal{E}_{AB}$ |
| “求螺绕环/螺线管/共轴或平行线互感 $M$”“顺/反串等效自感” | 第 5 章 电磁感应 | [第5章 `SOP-6`](第5章_电磁感应习题答案.md#sop-6自感互感与耦合线圈串联等效自感) | $L=\Psi/I$、$M=\Psi_{12}/I_1$；顺接 $L_1+L_2+2M$、反接 $L_1+L_2-2M$ |
| “无限长导线内磁能”“同轴电缆单位长度磁能与总自感” | 第 5 章 电磁感应 | [第5章 `SOP-7`](第5章_电磁感应习题答案.md#sop-7空间磁场能量密度积分与内外自感计算) | 按区算 $B(r)$ 积分 $W_{\mathrm{m}}=\int\frac{B^2}{2\mu}\mathrm{d}V$，再由 $L=\frac{2W_{\mathrm{m}}}{I^2}$ 反求含内自感总 $L$ |
| “多电源/含内阻复杂直流网”“基尔霍夫方程”“节点电压法/戴维南” | 第 6 章 电路 | [第6章 `SOP-1`](第6章_恒定电路与交流电路习题答案.md#sop-1直流电源特性与多电源复杂网络求解) | 先标参考节点与支路电流正方向，列 KCL/KVL 联立求解，功率平衡校验 |
| “电桥电阻网络等效”“$\Delta\text{--}Y$ 变换”“电桥平衡定位漏电故障” | 第 6 章 电路 | [第6章 `SOP-2`](第6章_恒定电路与交流电路习题答案.md#sop-2桥式电阻网络等效与电桥平衡测距) | 平衡时 $R_1 R_4=R_2 R_3$（中桥断开）；非平衡做 $\Delta\text{--}Y$ 或节点法 |
| “验证 $RC,L/R,\sqrt{LC}$ 量纲”“单 $R/L/C$ 元件交流电抗计算” | 第 6 章 电路 | [第6章 `SOP-3`](第6章_恒定电路与交流电路习题答案.md#sop-3电磁量纲分析与单元件电抗计算) | 换算统一 SI 基本量纲；$X_L=\omega L$、$X_C=1/(\omega C)$ |
| “混联交流支路相量图”“已知两支路电压/电流幅值求总电流与相位差” | 第 6 章 电路 | [第6章 `SOP-4`](第6章_恒定电路与交流电路习题答案.md#sop-4混联交流电路相量图与相位差分析) | 选公共电压(并联)或公共电流(串联)为基准相量，用几何余弦定理或直角分解 |
| “复阻抗/复导纳求解 $RLC$ 网络”“反求未知 $L,C,R$” | 第 6 章 电路 | [第6章 `SOP-5`](第6章_恒定电路与交流电路习题答案.md#sop-5复杂-rlc-交流电路阻抗复导纳与参数反求) | $\dot{Z}_L=\mathrm{j}\omega L,\dot{Z}_C=\frac{1}{\mathrm{j}\omega C}$，串联相加、并联导纳相加，模定有效值、幅角定相 |
| “有功/无功/视在功率”“提高功率因数 $\cos\varphi$ 并联/串联电容” | 第 6 章 电路 | [第6章 `SOP-6`](第6章_恒定电路与交流电路习题答案.md#sop-6交流电功率三角形与功率因数补偿) | $P=UI\cos\varphi$；并联补容 $C=\frac{P(\tan\varphi_1-\tan\varphi_2)}{\omega U^2}$ 保持原负载电压电流不变 |
| “$RC/RL$ 开关切换充放电”“时间常数 $\tau$”“$LC/RLC$ 自由振荡” | 第 6 章 电路 | [第6章 `SOP-7`](第6章_恒定电路与交流电路习题答案.md#sop-7一阶-lrrc-与二阶-lcrlc-暂态过程) | 一阶三要素法 $f(t)=f(\infty)+[f(0^+)-f(\infty)]e^{-t/\tau}$（$\tau_{RC}=RC,\tau_{RL}=L/R$） |
| “$LCR$ 串联谐振”“品质因数 $Q$”“谐振过电压/耐压校核与通频带” | 第 6 章 电路 | [第6章 `SOP-8`](第6章_恒定电路与交流电路习题答案.md#sop-8lcr-串联谐振品质因数-q-与耐压校核) | 谐振 $X_L=X_C,Z=R$；$U_L=U_C=QU$，注意校核元件耐压上限 |
| “圆板电容间 $\boldsymbol{E}=\boldsymbol{E}_0\cos\omega t$ 求位移电流与内外 $B(r,t)$” | 第 7 章 电磁理论 | [第7章 `SOP-1`](第7章_麦克斯韦电磁理论和电磁波习题答案.md#sop-1已知场强变化规律求位移电流与磁感应强度分布) | $I_{\mathrm{d}}=\varepsilon_0 S\frac{\mathrm{d}E}{\mathrm{d}t}$；板内 $B\propto r$，板外 $B\propto 1/r$，交界连续 |
| “给定 $C,f,U_m$ 求位移电流最大值 $I_{\mathrm{d},\max}$” | 第 7 章 电磁理论 | [第7章 `SOP-2`](第7章_麦克斯韦电磁理论和电磁波习题答案.md#sop-2由交变电压与电容参数求位移电流最大值) | 位移电流等于传导电流，$I_{\mathrm{d},\max}=I_{\mathrm{c},\max}=\omega C U_m=2\pi f C U_m$ |
| “已知交流电流峰值 $I_0$ 求圆板电容间磁场强度峰值 $H_0(r)$” | 第 7 章 电磁理论 | [第7章 `SOP-3`](第7章_麦克斯韦电磁理论和电磁波习题答案.md#sop-3由电路传导电流峰值反求电容器板间磁场强度峰值分布) | 全电流连续 $I_{\mathrm{d}0}=I_0$，板内 $H_0(r)=\frac{I_0 r}{2\pi R^2}$（与 $\omega$ 无关！） |
| “电台辐射功率 $\overline{P}$ 求距离 $r$ 处平均玻印亭矢量 $\overline{Y}$” | 第 7 章 电磁理论 | [第7章 `SOP-4`](第7章_麦克斯韦电磁理论和电磁波习题答案.md#sop-4辐射功率与平均玻印亭矢量的几何面积换算) | 半球面 $\overline{Y}=\frac{\overline{P}}{2\pi r^2}$、全空间各向同性球面 $\overline{Y}=\frac{\overline{P}}{4\pi r^2}$ |
| “由太阳辐照度/灵敏度反求 $E,H$ 有效值（方均根值）与峰值” | 第 7 章 电磁理论 | [第7章 `SOP-5`](第7章_麦克斯韦电磁理论和电磁波习题答案.md#sop-5由平均能流密度-overliney-与电磁场强-e-h-相互换算) | $\overline{Y}=E_{\mathrm{rms}}H_{\mathrm{rms}}=\frac{E_{\mathrm{rms}}^2}{Z_0}=\frac{1}{2}E_0 H_0$，分清 rms 与峰值差 $\sqrt{2}$ 倍 |

---

## 三、全书通用考场检查清单（防丢分最后 5 秒）

1. **高斯面 / 安培环路对称性与正方向**：使用高斯定理必确认封闭面法线**向外**；使用安培环路定理必确认电流正方向与环路绕向符合**右手螺旋定则**。
2. **自由源 vs 束缚源严格分工**：
   - 有电介质时，$\oint_S\boldsymbol{D}\cdot\mathrm{d}\boldsymbol{S}=\sum q_{0\text{内}}$（**仅自由电荷**），而 $\boldsymbol{E}=\boldsymbol{D}/(\varepsilon_0\varepsilon_{\mathrm{r}})$；
   - 有磁介质时，$\oint_L\boldsymbol{H}\cdot\mathrm{d}\boldsymbol{l}=\sum I_{0\text{内}}$（**仅传导电流**），而 $\boldsymbol{B}=\mu_0\mu_{\mathrm{r}}\boldsymbol{H}$；
   - 切勿混淆相对值（$\varepsilon_{\mathrm{r}},\mu_{\mathrm{r}}$）与绝对值（$\varepsilon=\varepsilon_0\varepsilon_{\mathrm{r}},\mu=\mu_0\mu_{\mathrm{r}}$）。
3. **方向定则与正负号**：
   - 磁场与位移电流激发磁场：**右手螺旋**（无负号）；
   - 感生电场环路：$\oint_L\boldsymbol{E}_{\mathrm{i}}\cdot\mathrm{d}\boldsymbol{l}=-\int_S\frac{\partial\boldsymbol{B}}{\partial t}\cdot\mathrm{d}\boldsymbol{S}$（有负号，**左手螺旋**）；
   - 动生电动势：$\boldsymbol{v}\times\boldsymbol{B}$ 由负极指向正极（**电源内部**方向）；
   - 电势梯度：$\boldsymbol{E}=-\nabla\varphi$，即 $E_x=-\frac{\mathrm{d}\varphi}{\mathrm{d}x}$（负斜率！）。
4. **交界面边值关系**：电介质界面 $D_{1n}=D_{2n}$、$E_{1t}=E_{2t}$（无自由面电荷）；磁介质界面 $B_{1n}=B_{2n}$、$H_{1t}=H_{2t}$（无自由面电流）；折射满足 $\frac{\tan\theta_1}{\varepsilon_{\mathrm{r}1}}=\frac{\tan\theta_2}{\varepsilon_{\mathrm{r}2}}$ 与 $\frac{\tan\theta_1}{\mu_{\mathrm{r}1}}=\frac{\tan\theta_2}{\mu_{\mathrm{r}2}}$。
5. **能量与虚功符号**：电容器插/拔介质先判“断电（恒 $Q$，用 $\frac{Q^2}{2C}$）”还是“接电（恒 $U$，用 $\frac{1}{2}CU^2$）”；求静电力恒 $Q$ 时 $F=-\frac{\partial W_{\mathrm{e}}}{\partial x}$，恒 $U$ 时 $F=+\frac{\partial W_{\mathrm{e}}}{\partial x}$。
6. **交流电峰值 vs 有效值与相角**：电压/电流表读数、额定值默认有效值（rms）；电磁波 $\overline{Y}=E_{\mathrm{rms}}H_{\mathrm{rms}}=\frac{1}{2}E_0 H_0$；复阻抗角 $\varphi>0$ 为感性（电压超前电流）。
7. **单位与常数换算铁律**：
   - $1\ \mathrm{Gs}=10^{-4}\ \mathrm{T}$；$1\ \mathrm{eV}=1.602\times 10^{-19}\ \mathrm{J}$；$1\ \mathrm{emu}=10^{-3}\ \mathrm{A\cdot m^2}$；
   - `7-5` 指定 $1\ \mathrm{cal}=4.19\ \mathrm{J}$；电容 $\mathrm{\mu F}=10^{-6}\ \mathrm{F}$、$\mathrm{pF}=10^{-12}\ \mathrm{F}$；
   - 计算面积分与磁路时把 $\mathrm{cm},\mathrm{mm},\mathrm{cm^2},\mathrm{mm^2}$ 全部化为 $\mathrm{m},\mathrm{m^2}$；注意区分单匝 $\Phi$ 与全磁链 $\Psi=N\Phi$。
8. **球面面积与退偏/边界校验**：各向同性辐射除以 $4\pi r^2$，地面半球辐射除以 $2\pi r^2$；写完分段函数 $\boldsymbol{E}(r),\varphi(r),\boldsymbol{B}(r)$ 必做交界连续性与 $r\to\infty$ 极限检查。
