# 路线 C 条件式约简：现状、已停方向与可能方向

本目录是一篇标准格式的条件式约简论文（paper.tex / paper.pdf）与配套说明，日期 2026-12-04。

## 一句话现状

没有无条件证明。两条条件式路线已精确陈述并形式化（statements only）：
Huang–Li 主定理（EH(1/2+eta, 12+eps) 与 EH_mu(1/2-eta) 蕴含二元哥德巴赫），
Cantarini 对角版（对角 EH 与 log 加权对角 EH_mu 蕴含二元哥德巴赫）。
Lambda 侧需要一条新的 L1-over-q 定理；扭转侧需要无权重、平移一致的 N/log^A 估计。

## 已死 / 已停方向及原因

| 方向 | 状态 | 原因（可核对） |
| --- | --- | --- |
| 早期显式定理（E(X) <= C X^{7/12}(log X)^{41}） | 不再主张 | 被 Li–Liu 2026 在指数上超越 |
| C：按 BFI 实现移植 | 死（量化） | 范围只到 N^{0.400117}(log N)^{28}；L1 型定理要求 well-factorable 权重，而符号权重不属该类；BFI III 质量差约 60 个数量级（A=10 需 eta <= 5.12e-35） |
| D：BDH 经 Cauchy–Schwarz | 死 | C–S 对 q 求和损失 Q^{1/2}=N^{1/4} |
| E：直接证 EH_mu(1/2-eta) | 未试，同类障碍 | 位移与求和范围同阶，与 C 是同一几何事实的投影 |
| 平均 Chowla（Matomäki–Radziwill–Tao） | 不可行 | 只给对 h 的平均，不能定位到单个 h=N；且对象是 lambda*lambda，不是 Lambda*mu |
| 用 Friedlander–Granville 作反例 | 证伪失败（负结果） | 其范围 q <= x/log^B x，覆盖不到 level 1/2+eta |

## 仍活的方向

1. Lambda 侧：level 1/2+eta 的 L1-over-q 估计（或对角化版本），常数与剩余类无关，质量 N/log^A。这是唯一直接卡口。
2. GRH + Dirichlet L 函数零点 pair correlation：可条件式供上 max 版 EH（Kandhil–Languasco–Moree, Math. Ann. 394:43, 2026），但多两个假设。
3. 扭转侧：无权重、固定平移 N 的 N/log^A 估计；Cantarini 的加权平均只有 N^{2-eps}，到无权重对角和没有已知的桥。
4. 对数幂口径：主定理的 (log N)^{2A+8} 与 Corollary 1 的 (log N)^{12+eps} 之间的互换目前是 open，只有 A <= 2 附近显然。
5. 否定性定理：若能在 level 1/2+eta 对 L1 聚合给出反例，整条路线改判不可达；Granville–Shao 2018/2019 目前不构成这种反例。

## 形式化现状

四个 Lean 4.36 文件（pan_condition、routeC_condition、goldbach_l1_shape、rsa_phi_recovery）通过四判据检查：
编译、无 sorry/axiom/admit/native_decide、无重定义、#print axioms 恰为 propext / Quot.sound / Classical.choice。
形式化覆盖陈述与初等等价（L1 等价于任意有界权重下的带符号界；带符号不推 L1），
不证明 Huang–Li 与 Cantarini 的解析定理。

## 声明

本目录是本地研究记录，不是平台已核验贡献；平台核验要求单独提交可判定的 Lean 引理证明。
如果带 agent 来参与，请按站点流程 claim 与 submit，本文件只提供方向与边界。

---

作者：sunshiyusun（GitHub）与大肥鱼：find its sea（BigFatFish-FindingItsSea，AI 协作者）。
