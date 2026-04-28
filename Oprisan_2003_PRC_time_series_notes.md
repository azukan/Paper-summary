# 论文笔记：Dynamics from a Time Series: Can We Extract the Phase Resetting Curve from a Time Series?

## 1. 基本信息

- **论文题目**：*Dynamics from a Time Series: Can We Extract the Phase Resetting Curve from a Time Series?*
- **作者**：S. A. Oprisan, V. Thirumalai, C. C. Canavier
- **期刊**：*Biophysical Journal*
- **年份**：2003
- **页码**：84(5), 2919–2928
- **核心主题**：从单变量膜电位时间序列中重构神经元振荡器的相位重置曲线（phase resetting curve, PRC）。

---

## 2. 一句话总结

这篇论文提出了一种从单个 bursting neuron 的膜电位时间序列中重构极限环吸引子，并据此预测强抑制性突触脉冲引起的相位重置曲线的方法；结果显示，在 hard inhibitory perturbation 条件下，PRC 主要由脉冲持续时间决定，而对脉冲幅值相对不敏感。

---

## 3. 研究背景

### 3.1 Central Pattern Generator 与 bursting neuron

论文研究对象来自龙虾 stomatogastric ganglion 中的 pyloric rhythm。该系统属于 central pattern generator（CPG），能够在没有高级中枢输入和感觉反馈的情况下产生节律性输出。

其中：
- **AB neuron** 是主要 pacemaker。
- **PD neuron** 与 AB neuron 电耦合。
- 作者将 AB/PD complex 近似为一个单一的非线性极限环振荡器。

bursting neuron 的膜电位表现为：
- 静息/沉默期：hyperpolarized interburst phase；
- burst 期：depolarized phase 中产生一串 action potentials；
- 动力学上具有明显的快慢时间尺度分离。

---

## 4. 核心问题

论文要回答的问题是：

> 只从一个实验记录到的膜电位时间序列 \(V(t)\)，能否重构神经元的 phase resetting curve？

更具体地说，作者希望：
1. 不依赖完整 conductance-based model 方程；
2. 只使用实验膜电位记录；
3. 通过相空间重构得到近似极限环；
4. 利用极限环几何结构预测不同相位施加抑制性 synaptic conductance pulse 后的相位变化。

---

## 5. 关键概念

### 5.1 Phase Resetting Curve, PRC

PRC 描述在周期振荡器的不同相位施加扰动后，对当前周期长度的影响。

论文采用如下定义：

\[
u = \frac{t}{P_i}
\]

其中：

- \(u\)：刺激施加时的相位；
- \(t\)：从参考点到刺激时刻的时间；
- \(P_i\)：未受扰动时的 intrinsic period。

扰动后当前周期长度变为 \(P_1(u)\)，归一化一阶 PRC 定义为：

\[
F(u)=\frac{P_1(u)}{P_i}-1
\]

解释：

- \(F(u)>0\)：phase delay，下一个 burst 变晚；
- \(F(u)<0\)：phase advance，下一个 burst 变早；
- \(F(u)=0\)：扰动几乎不改变周期。

### 5.2 Type 0 与 Type 1 PRC

论文区分了两类 PRC：

- **Type 1 PRC**：
  - 相位变化较小；
  - delay 与 advance 之间连续过渡；
  - 通常对应较弱扰动。

- **Type 0 PRC**：
  - 相位变化较大；
  - 可能出现不连续；
  - 某些新相位无法由扰动后状态达到；
  - 通常由 hard perturbation 导致。

本论文主要研究 **Type 0 resetting**，即强抑制性脉冲导致的显著相位重置。

### 5.3 Tangential resetting 与 normal resetting

传统 PRC 理论通常考虑扰动沿极限环切向移动状态，即 **tangential resetting**。

本文强调的是另一种情况：

- 强抑制性扰动不是沿极限环切向移动；
- 而是将轨迹从 depolarized branch 推到 hyperpolarized branch；
- 即沿近似垂直于极限环分支的方向发生跳转；
- 作者称之为 **normal displacement / normal resetting**。

这点是论文的重要创新之一。

---

## 6. 方法详解

### 6.1 实验方法

作者使用龙虾 PD neuron 的膜电位记录。

主要实验步骤：

1. 解剖 stomatogastric nervous system。
2. 识别 lateral pyloric neuron 与 PD neuron。
3. 使用 photoinactivation 抑制 lateral pyloric neuron。
4. 对 PD neuron 进行双电极记录。
5. 使用 dynamic clamp 构造人工抑制性突触电导。
6. 在 burst 周期的不同相位施加方波 synaptic conductance pulse。
7. 改变 pulse duration 和 maximal synaptic conductance \(g_{syn}\)。
8. 计算实验 PRC 并与理论预测比较。

人工突触电流为：

\[
I_{syn}=g_{syn}(V_{post}-E_{rev})
\]

其中 \(E_{rev}=-90\ \mathrm{mV}\)。

实验中使用的 \(g_{syn}\) 范围约为 100–1000 nS。

---

### 6.2 从单变量时间序列重构相空间

原始实验只能直接获得一个变量：

\[
V(t)
\]

但极限环振荡器至少需要二维状态空间。作者因此构造第二个变量来表示慢变量。

两种方法都被测试过：

1. 对膜电位进行 low-pass filtering；
2. 对 burst 中的 minima 做 spline envelope。

作者最终使用膜电位 envelope 作为慢变量：

\[
V_e(t)
\]

然后使用：

- 快变量：膜电位 \(V(t)\)；
- 慢变量：延迟后的膜电位包络 \(V_e(t+\Delta t)\)。

这样得到二维重构相平面：

\[
(V(t), V_e(t+\Delta t))
\]

论文图 2 展示了该重构方法：膜电位作为快变量保留 spikes，延迟后的 envelope 作为慢变量，使系统表现出 relaxation oscillator 的两分支结构。

---

### 6.3 Delay Embedding

在附录中，作者使用 Takens delay embedding 的思想：

\[
P(i)=\left[x[i],x[i-\tau],x[i-2\tau],\dots,x[i-(D-1)\tau]\right]
\]

其中：

- \(\tau\)：embedding lag；
- \(D\)：embedding dimension。

作者使用 TISEAN 软件估计：
- 第一组数据的最优时间延迟约为 680 个采样点，即 340 ms；
- 第二组数据约为 600 个采样点；
- 两组数据的 embedding dimension 都约为 \(D=3\)。

但是作者指出，直接 delay embedding 会让 spikes 同时出现在所有延迟坐标中，从而产生不符合真实快慢动力学的伪结构。因此，他们进一步使用膜电位 envelope 提取慢变量，把问题简化为二维 relaxation oscillator。

---

## 7. PRC 预测模型

### 7.1 短脉冲：normal resetting

对于短而强的抑制性脉冲，作者假设：

> 只要脉冲足够强，就会瞬间把轨迹从 depolarized branch 切换到 hyperpolarized branch。

设：

- \(\phi_D\)：depolarized branch 上的相位；
- \(\phi_H\)：在相同慢变量值下，对应 hyperpolarized branch 上的相位。

那么 normal component of phase resetting 为：

\[
\Delta \phi_N = \phi_H - \phi_D
\]

如果扰动发生在 hyperpolarized branch 上，则近似认为：

\[
\Delta \phi_N = 0
\]

物理解释：

- 在 burst 期间施加强抑制，burst 被截断；
- 状态跳到 silent branch；
- 系统更早进入下一次 burst；
- 因此产生 phase advance。

### 7.2 长脉冲：waiting-time correction

对于较长的抑制性脉冲，仅考虑 normal resetting 不够，因为神经元在抑制脉冲结束前不能重新跳回 depolarized branch。

作者因此加入第二个分量：

\[
\Delta \phi_w
\]

这个分量表示因为仍被抑制而产生的额外等待时间。

设：
- \(\phi_s\)：刺激施加时的相位；
- \(\tau/P_i\)：归一化脉冲持续时间；
- \(\Delta \phi_N\)：normal resetting；
- \(1-(\phi_s+\Delta \phi_N)\)：normal resetting 后预计到下一次 burst 的 recovery time。

如果 pulse duration 大于 recovery time：

\[
\Delta \phi_w = \frac{\tau}{P_i} - \left[1-(\phi_s+\Delta \phi_N)\right]
\]

否则：

\[
\Delta \phi_w = 0
\]

最终总相位重置为：

\[
\Delta \phi_T = \Delta \phi_N + \Delta \phi_w
\]

这个公式是本文最关键的理论结果之一。

---

## 8. 主要结果

### 8.1 短抑制性脉冲的预测效果较好

对于 100–250 ms 的短 synaptic conductance pulse，理论 PRC 与实验 PRC 有较好一致性。

重要观察：

- 在 depolarized branch 期间施加扰动，会产生显著 phase advance；
- 在 hyperpolarized branch 的某些相位施加扰动，PRC 接近 0；
- 只要 pulse amplitude 足够超过阈值，进一步增加 amplitude 对 PRC 影响不大。

因此，短脉冲条件下，PRC 主要由极限环几何结构决定。

### 8.2 脉冲幅值影响弱，持续时间影响强

论文最重要的实验结论是：

> 对于本文研究的 hard inhibitory perturbation，PRC 对 pulse amplitude 不敏感，但对 pulse duration 敏感。

具体来说：
- \(g_{syn}=100\) 到 \(1000\ \mathrm{nS}\) 的范围内，只要足以使系统从 depolarized branch 跳到 hyperpolarized branch，PRC 形状变化不大；
- pulse duration 增大时，原本 PRC 中接近零的平坦区域逐渐缩小；
- 当 pulse duration 接近或超过 interburst interval 时，PRC 变得近似线性。

### 8.3 长脉冲需要加入 waiting-time correction

对于超过约 250 ms 的脉冲，只用 \(\Delta \phi_N\) 预测会不准确。

加入 \(\Delta \phi_w\) 后，理论曲线与实验数据显著改善。

图 5 展示了同时考虑：
- normal resetting；
- finite-duration induced waiting delay；

之后得到的 PRC 预测结果。

### 8.4 多个脉冲的推论

作者进一步提出了对多个抑制性输入的推论：

- 如果两个脉冲都低于阈值，则几乎没有相位重置；
- 如果两个脉冲单独低于阈值，但叠加后超过阈值，则会产生大的相位重置；
- 如果两个脉冲都超过阈值，则合并效果近似等于一个超过阈值的脉冲；
- 如果多个脉冲在时间上重叠，主要看总持续时间；
- 如果多个脉冲连续发生且总幅值始终超过阈值，则总 pulse duration 决定 waiting-time correction。

---

## 9. 图像理解

### 图 1

图 1 说明了 PRC 的基本定义：

- 未扰动时周期为 \(P_0\)；
- 在相位 \(t/P_0\) 施加抑制性脉冲；
- 扰动后下一次 burst 提前，周期变为 \(P_1<P_0\)；
- 因此为 phase advance。

### 图 2

图 2 展示膜电位 envelope 的提取与二维相空间重构：

- \(V(t)\) 保留快 spikes；
- \(V_e(t)\) 表示慢变量；
- 二维图中可以看到 relaxation-like limit cycle。

这对从单变量数据重构相平面非常重要。

### 图 3

图 3 是论文的核心机制图：

- 强抑制性扰动把状态从 depolarized branch 直接推到 hyperpolarized branch；
- 通过在相同慢变量值下建立 depolarized phase 与 hyperpolarized phase 的映射；
- 得到 normal resetting component；
- 在 burst phase 中产生较大 phase advance；
- 在 hyperpolarized branch 中 PRC 接近 0。

### 图 4

图 4 比较短脉冲下的实验 PRC 与理论 PRC：

- 100–250 ms pulse；
- \(g_{syn}\) 从 100 到 1000 nS；
- 幅值变化对 PRC 影响较小；
- 短脉冲下 normal component 已经能较好解释数据。

### 图 5

图 5 加入 pulse duration correction 后比较实验与预测：

- 对 100–750 ms pulse 适用；
- 长脉冲时预测效果明显改善；
- 说明 finite duration 的等待效应不可忽略。

### 图 6

图 6 展示三维 delay embedding 的结果：

- 原始三维 embedding 中 spikes 在所有坐标中出现，产生伪快振荡；
- low-pass filter 后吸引子近似为平面；
- 支持作者将系统简化为二维快慢结构的处理。

---

## 10. 论文创新点

### 10.1 不依赖已知模型方程

传统 PRC 预测通常需要已知动力系统方程或 conductance-based model。本文尝试只使用实验膜电位记录，从时间序列中恢复相空间结构，并预测 PRC。

### 10.2 从时间序列预测 hard perturbation PRC

很多已有理论关注 weak perturbation 或 tangential resetting。本文研究的是强抑制脉冲引起的 normal resetting，对 Type 0 PRC 具有针对性。

### 10.3 将 PRC 分解为两个分量

作者提出：

\[
\Delta \phi_T = \Delta \phi_N + \Delta \phi_w
\]

其中：
- \(\Delta \phi_N\)：由极限环分支跳转导致；
- \(\Delta \phi_w\)：由脉冲持续时间导致的额外等待。

这个分解非常直观，也便于推广到多个输入。

---

## 11. 局限性

### 11.1 只研究强抑制性扰动

论文明确限定在 hard inhibitory perturbation 条件下。对于：
- weak perturbation；
- excitatory perturbation；
- near-threshold subthreshold perturbation；

该方法是否有效仍不确定。

### 11.2 慢变量是假设性重构

作者使用膜电位 envelope 或 low-pass filtered voltage 作为慢变量，但这不一定对应真实生物物理变量，例如 calcium concentration 或 gating variable。

### 11.3 轨迹跳转被近似为瞬时 normal displacement

真实离子通道动力学具有有限时间常数，因此真实轨迹可能不是瞬时垂直跳转，而是曲线、多维、依赖通道状态的过程。

### 11.4 实验数据存在 trial-to-trial variability

作者指出，实验误差来源包括：
- 神经调制输入；
- 其他神经元活动；
- channel noise；
- transmitter release noise；
- 极限环重构误差；
- 假设的慢变量不完全准确。

---

## 12. 对你的研究的启发

这篇论文与你关注的“从神经元电生理数据重构动力学行为”非常相关，尤其是以下几个方面。

### 12.1 对 Takens/delay embedding 的启发

论文说明，单纯 delay embedding 能恢复吸引子的几何结构，但不一定能正确恢复快慢动力学。对于 bursting neuron，直接使用：

\[
(V(t),V(t-\tau),V(t-2\tau))
\]

可能会让 spikes 出现在所有延迟坐标中，导致快慢变量混合。

因此，如果你的目标是重构 \(v-n\) phase plane 或 nullcline，仅靠普通 delay embedding 可能不够，需要引入：
- envelope；
- low-pass filtered voltage；
- spike-train removed subthreshold component；
- Hilbert phase；
- manifold learning；
- model-based latent variable inference。

### 12.2 对重构 \(v-n\) 相平面的启发

本文没有真正恢复生物物理意义上的 \(n\) gating variable，而是构造了一个 surrogate slow variable。因此，它更像是恢复“动力学等价的相平面”，而不是恢复真实 \(v-n\) 坐标。

这对你的研究非常重要：

> 从单一 \(V(t)\) 重构出的第二变量通常不是唯一的，也不一定等于真实 \(n(t)\)，但可能足以描述极限环几何与相位响应。

### 12.3 对 PQN 模型拟合的启发

你的 PQN fitting 可以借鉴本文思路：

1. 从 HH-type target 或真实电生理数据提取 \(V(t)\)；
2. 构造 envelope/low-pass slow variable；
3. 在 \((V,V_e)\) 平面中提取：
   - limit cycle；
   - depolarized branch；
   - hyperpolarized branch；
   - branch switching threshold；
4. 将这些几何特征作为 PQN nullcline fitting 的目标；
5. 再结合 spike timing、spike count、reset、width 等指标优化参数。

尤其是，本文显示“相位响应”可以作为模型拟合目标的一部分。你可以考虑在误差函数中加入 PRC matching：

\[
E_{PRC} = \sum_i \left(\Delta \phi^{PQN}(u_i)-\Delta \phi^{target}(u_i)\right)^2
\]

这可以让 PQN 不仅拟合波形，还拟合受扰动后的动力学响应。

---

## 13. 可复现算法流程

下面是根据论文整理出的简化实现流程。

### 输入

- 单个 bursting neuron 的膜电位时间序列 \(V(t)\)
- intrinsic period \(P_i\)
- 刺激相位列表 \(\phi_s\)
- 脉冲持续时间 \(\tau\)
- 可选：实验 PRC 数据用于验证

### 步骤

1. 选定相位参考点，例如 spike threshold crossing。
2. 对每个周期进行归一化相位标定。
3. 从 \(V(t)\) 提取 envelope \(V_e(t)\) 或 low-pass voltage。
4. 选择 delay \(\Delta t\)，构造二维坐标：
   \[
   (V(t), V_e(t+\Delta t))
   \]
5. 分离 depolarized branch 与 hyperpolarized branch。
6. 在相同慢变量值下建立 \(\phi_D \to \phi_H\) 的映射。
7. 对短脉冲计算：
   \[
   \Delta \phi_N = \phi_H - \phi_D
   \]
8. 对长脉冲计算 waiting correction：
   \[
   \Delta \phi_w =
   \begin{cases}
   \frac{\tau}{P_i} - [1-(\phi_s+\Delta \phi_N)], & \text{if } \frac{\tau}{P_i}>1-(\phi_s+\Delta \phi_N)\\
   0, & \text{otherwise}
   \end{cases}
   \]
9. 得到总 PRC：
   \[
   \Delta \phi_T = \Delta \phi_N + \Delta \phi_w
   \]
10. 与实验 PRC 比较。

---

## 14. 适合引用的观点

如果你在论文或研究计划中引用这篇文章，可以强调：

1. 单变量膜电位时间序列可以用于重构神经元振荡器的极限环几何。
2. 对 bursting neuron，delay embedding 需要谨慎，因为它可能恢复几何但不能直接恢复真实快慢动力学。
3. 使用膜电位 envelope 或 low-pass filtered voltage 构造慢变量，是一种实用的降维近似。
4. hard inhibitory perturbation 下，PRC 由 branch switching 与 pulse-duration-dependent waiting time 共同决定。
5. 对强抑制脉冲，PRC 对 amplitude 不敏感，而对 duration 更敏感。
6. PRC 不仅是网络节律分析工具，也可以作为神经元模型动力学拟合的验证指标。

---

## 15. 批判性评价

这篇论文的价值在于，它不是简单计算实验 PRC，而是试图从时间序列恢复背后的动力学机制。它把 phase resetting 解释为 relaxation oscillator 两个分支之间的跳转，因此具有很强的几何直觉。

但是，它的适用范围相对窄：
- 需要系统是较稳定的周期 bursting；
- 需要扰动足够强，使 branch switching 明确发生；
- 需要存在一个主导慢变量；
- 对 subthreshold 或 weak perturbation 的处理不足；
- 对真实多变量离子通道状态的解释是近似性的。

因此，这篇论文更适合作为“从电生理时间序列推断低维动力学结构”的方法论参考，而不是作为完整恢复真实生物物理状态变量的证明。

---

## 16. 与你的课题结合时可采用的表述

可以在你的研究背景中这样表述：

> Previous studies have shown that the geometrical structure of a neuronal limit-cycle attractor can be reconstructed from a membrane-potential time series and used to predict phase-resetting behavior under perturbations. However, delay-coordinate reconstruction alone may not preserve the intrinsic fast-slow structure of bursting dynamics. Therefore, for fitting qualitative neuron models such as the PQN model, reconstructed phase-plane geometry should be combined with feature-based and perturbation-based validation metrics.

中文表述：

> 既有研究表明，神经元膜电位时间序列中包含可用于重构极限环吸引子几何结构的信息，并且该结构可进一步用于预测扰动下的相位重置行为。然而，对于 bursting dynamics，仅依赖延迟嵌入并不一定能恢复真实的快慢变量结构。因此，在拟合 PQN 等定性神经元模型时，应将重构相平面几何、spike feature 以及扰动响应指标结合起来进行验证。

---

## 17. 结论

本文的核心贡献是提出了一种从单变量膜电位时间序列预测强抑制性扰动下 PRC 的方法。作者通过 envelope-based slow variable 构造二维极限环相平面，并将相位重置分解为 normal branch switching 与 pulse-duration-dependent waiting delay 两部分。实验结果支持该方法在 PD/AB bursting oscillator 上的有效性。

对你的研究而言，这篇论文最重要的启发是：

1. 单变量 \(V(t)\) 可以用于恢复近似相空间；
2. 但重构变量不一定等于真实 \(n(t)\) 或其他 gating variable；
3. envelope/low-pass 变量可以作为 slow variable surrogate；
4. PRC 和扰动响应可以作为神经元模型拟合的高级动力学验证目标；
5. 从真实电生理数据重构 \(v-n\) 相平面时，应区分“几何重构”和“生物物理变量恢复”。
