# 幕一 · 序幕：11 月的大事件——数学家、Claude 与 Lean 的多内核验证

2026 年 11 月，一条消息同时落在数学圈与 AI 圈：黎曼猜想有了一个机器检验的 Lean 证明。更准确地说，是广义黎曼猜想（GRH，对所有 Dirichlet L 函数）的形式化证明，由数学家 Levent Alpöge 与 Claude（AI）合作完成——项目自述第一行就写着：「The proof is Levent Alpöge's, with Claude.」（证明是 Levent Alpöge 的，与 Claude 合作。）

它凭什么被认真对待？靠的不是宣称，而是三层可复核的机器读数：

1. **内核重放**：全部源文件在固定的 Lean v4.35.0 与指定 Mathlib 版本下编译通过、无 sorry 占位，并经 Lean 自身内核逐文件重放；
2. **公理清点**：五个主定理只依赖 Lean 的三条标准公理（propext、Classical.choice、Quot.sound），可用 PrintAxioms 现场列出；
3. **独立复核**：项目另附 Challenge.lean（把五条定理留成 sorry 空位）与 Comparator 工具配置，由 Lean 官方 Comparator 对照主文件把证明再查一遍——多一道彼此独立的把关。

与现有数学库的接口也清楚：Statements.lean 用 Mathlib 的语言陈述定理，其中 RiemannZetaZerosOnLine 是 Mathlib 的 RiemannHypothesis 旁的第二个命名命题，二者定义上相等——这不是另起炉灶的新猜想，而是把已有猜想放进机器可检查的表述里。论文底本为 arXiv:2612.13303。

体量供参考：紧凑版约 76,000 行代码，另有一个约 300,000 行的可读版。

**必须写明的边界**：以上全部只是「机器内核接受了这份证明」的核对读数，不等于学界接受——README 未载任何同行评审或克雷研究所评审记录；本系列全部产出均为核对/复算/重述级，不冒领任何原创数学。
