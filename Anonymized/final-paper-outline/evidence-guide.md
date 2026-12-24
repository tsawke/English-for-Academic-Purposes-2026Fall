# Evidence 解读与写作使用指南

**对应题目：Humans vs. AI: Who Knows When to Cut Their Losses?**

这里的 AI 指 artificial intelligence（人工智能）。当前立场是：当项目未来的成本与收益能够明确说明时，让经过相应任务验证的 AI 先提出继续或停止的建议，再由管理者核查具体情况。讨论的重点是“谁先提出财务判断”，而非把全部管理责任交给系统。

下面的六条证据按 outline 中的出现顺序编号。其中证据 1 和证据 3 来自同一篇论文，分别服务于“减少特定偏差”和“跨情境保持一致”两个理由。最后一组 Evidence 同时提供反方依据和回应所需的研究材料。

## 证据 1：AI 在沉没成本情境中的潜在优势

**位置与来源：** Supporting reason 1 的第一条；Y. Chen et al.（2025），《Manufacturing & Service Operations Management》的期刊实证论文。摘录位于正式发表版第 364 页。[论文与出版信息](https://doi.org/10.1287/msom.2023.0279)。

**大概讲了什么：** 研究让模型回答行为决策情境题，并与既有文献记录的人类偏差比较。作者发现，测试的 GPT-4 在沉没成本题上较少表现出相应偏差。GPT-4 是这里测试的具体模型名称。

**你可以怎么用：** 用它支持 AI 能为项目评估提供一个较少受过去投入牵引的起点。先说明“已经花了很多钱”为什么可能误导判断，再把注意力转向“接下来投入是否值得”。

**可用英文转述：** The tested GPT-4 model showed less susceptibility to sunk-cost bias in behavioral decision scenarios, suggesting a potential role in initial project assessment (Y. Chen et al., 2025, p. 364).

**使用边界：** 这项比较依赖情境题和已有的人类行为研究，不能直接写成 AI 在真实项目退出决策中已全面胜过经理。核对范围为论文正文及沉没成本实验附录。

## 证据 2：人类确实可能受到沉没成本影响

**位置与来源：** Supporting reason 1 的第二条；Roth et al.（2015），《Business Research》的期刊元分析论文。摘录位于第 99 页的摘要。元分析指把多项既有研究的结果汇总分析。[开放论文](https://doi.org/10.1007/s40685-014-0014-8)。

**大概讲了什么：** 汇总结果支持货币沉没成本效应的存在，但效应强弱会随决策类型和其他条件变化。过去的不可回收支出，可能增加人们继续使用或继续投入的倾向。

**你可以怎么用：** 这条证据负责建立“人类判断为什么需要帮助”。随后接证据 1，形成“存在可研究的问题，因此值得考虑特定 AI 的辅助作用”的论证链。

**可用英文转述：** A meta-analytic review found evidence of monetary sunk-cost effects, although their magnitude depended on the type of decision (Roth et al., 2015).

**使用边界：** 它证明的是人类决策中存在这种倾向，未比较 AI 与人类。避免据此断言每个人都会犯错，或凡是已经亏损的项目都应立即停止。核对范围包括摘要和正文对决策类型的区分。

## 证据 3：在不同情境中保持建议的一致性

**位置与来源：** Supporting reason 2 的证据；仍为 Y. Chen et al.（2025）。outline 摘录位于第 354 页摘要；更具体的沉没成本结果见第 360 页 Table 2，以及 Online Appendix B.2.8 的 ec44-ec45 页和 Figure B15。[正文](https://doi.org/10.1287/msom.2023.0279)；[实验附录](https://pubsonline.informs.org/doi/suppl/10.1287/msom.2023.0279/suppl_file/msom.2023.0279.sm1.pdf)。

**大概讲了什么：** 摘要概括了模型在多类业务情境中的回答一致性；沉没成本结果表中，GPT-4 在三种情境下均被归为理性反应。后者为本题提供了更具体的依据。

**你可以怎么用：** 本段讨论“换了业务背景之后，建议能否保持稳定”。Reason 1 讨论偏差方向，Reason 2 讨论不同情境下的表现稳定性。把这一差别写清楚，两个理由才能各自成立。

**可用英文转述：** GPT-4 was classified as rational in all three sunk-cost settings reported in the study, suggesting stability across the tested contexts (Y. Chen et al., 2025, Table 2).

**使用边界：** 摘要的一致性表述涉及整项研究，需结合表格和附录解释本题。其理性分类部分依赖未检出相应偏差的统计结果，不能等同于每次回答都正确，也不能证明模型内部始终采用相同规则。这条与证据 1 属于同一研究的不同观察。

## 证据 4：AI 也可能保留沉没成本偏差

**位置与来源：** Counterargument / Refutation 后证据区的第一条；Z.-S. Chen et al.（2026），《Group Decision and Negotiation》的期刊实证论文。摘录位于出版方摘要第 1 段。[出版方摘要](https://doi.org/10.1007/s10726-026-10017-w)。

**大概讲了什么：** 研究将四种大语言模型（large language models，LLMs）的情境题表现与 306 名人类参与者比较。模型也会呈现沉没成本敏感性，具体表现会随模型和使用条件变化。

**你可以怎么用：** 先认真承认反方的强点：选择 AI 并不自动消除偏差。再回应说，自己的主张针对经过验证、适用于明确任务的系统。这样回应反方，依靠的是适用范围与验证要求。

**可用英文分析句：** Model-dependent sunk-cost sensitivity makes task-specific validation essential when considering AI for an initial advisory role (Z.-S. Chen et al., 2026).

**使用边界：** 上面的验证要求是基于研究提出的使用建议。当前核对的是出版方摘要；摘要未提供各模型在沉没成本题中的具体效应量。它与 2025 年论文的模型和条件不同，两篇结果不能简单拼成统一的优劣排名。

## 证据 5：过去投入有时包含对未来有用的信息

**位置与来源：** 最后一组 Evidence 的第二条；McAfee et al.（2010），《Economic Inquiry》的经济学理论论证论文。摘录位于出版方摘要第 2 段。[出版方摘要](https://doi.org/10.1111/j.1465-7295.2008.00184.x)；[开放作者稿](https://www.suemialon.net/research/RevisedSunkCostsMatterApril2007.pdf)。

**大概讲了什么：** 作者说明，一些看似受沉没成本影响的行为，也可能包含理性因素，例如过去投入所揭示的信息，以及声誉、资金和时间约束。已经花的钱，有时让决策者更了解项目。

**你可以怎么用：** 它既能加强反方，也能帮助你作更准确的回应：区分“舍不得已经花掉的钱”与“根据过去投入获得的新信息评估未来”。人工复核可以保留这些有用信息。

**可用英文分析句：** A project review should distinguish the unrecoverable amount already spent from information about future prospects revealed by that expenditure (McAfee et al., 2010).

**使用边界：** 文章没有比较 AI 与人类；人工复核的安排是你的论证方案。这里以 2010 年正式发表信息引用，摘要摘录已核对；关于项目信息的展开同时参考了 2007 年开放作者稿。

## 证据 6：AI 辅助的效果取决于具体任务

**位置与来源：** 最后一组 Evidence 的第三条；Dell'Acqua et al.（2026），《Organization Science》的期刊实证论文。摘录来自出版方摘要第 1 段，采用这一定位可避开提前出版版与正式期刊版的页码差异。[出版信息](https://doi.org/10.1287/orsc.2025.21838)；[开放全文](https://www.hbs.edu/ris/Publication%20Files/dell-acqua-et-al-2026-navigating-the-jagged-technological-frontier_5c589c8c-fbb5-458f-b285-c944746cd717.pdf)。

**大概讲了什么：** 涉及 758 名顾问的实验发现，AI 辅助对不同任务的效果有差异：一些任务上的表现改善，某项复杂业务判断的正确性却下降。核对范围包括摘要和正文实验说明。

**你可以怎么用：** 用它支持 refutation 中的任务限制：给 AI 安排经过验证的财务评估任务，并由管理者检查关键背景。反驳的重点是怎样控制使用条件，区别于前面论述的偏差和一致性优势。

**可用英文转述：** The effects of AI assistance varied across professional tasks, supporting careful attention to task suitability before relying on its recommendations (Dell'Acqua et al., 2026).

**使用边界：** 研究比较的是使用 AI 与未使用 AI 的顾问，未直接比较独立 AI 与经理的项目终止决策。论文支持的是重视任务匹配；本文提出的项目评估流程仍是据此作出的推论。

## 写正文时怎样组合这些材料

**Supporting paragraph 1：** 先用 Roth et al.（2015）说明人类沉没成本效应，再用 Y. Chen et al.（2025）说明特定 AI 的潜在优势，最后解释两者为何支持让 AI 提供初始评估。

**Supporting paragraph 2：** 用 Y. Chen et al.（2025）的摘要、Table 2 和附录讨论跨情境表现。引用不同位置仍属于同一篇文献；这一段的中心是稳定性，不再重复第一段关于偏差为何发生的解释。

**Counterargument and refutation paragraph：** 先结合 Z.-S. Chen et al.（2026）和 McAfee et al.（2010）承认 AI 偏差与背景信息的重要性，再借助 McAfee 与 Dell'Acqua 的研究提出限定任务、核查信息的回应。把研究发现与自己的使用建议分清楚。

课程对完整正文的要求包括每个主体段至少两处作者-年份引用、最多一处直接引文。outline 是备选证据库；写正文时选取合适材料，其余用自己的话转述并引用。

**可自行展开的假设例子：** 假设只考虑以下收支：项目已经花了 100 万元，还需追加 20 万元。如果未来收入预计只有 12 万元，继续投入的净回报为负 8 万元；若未来收入预计为 30 万元，则净回报为正 10 万元。这个例子用来解释“看未来增量收支”，并非某篇论文报告的真实案例。实际论证还应考虑退出成本、风险和其他相关后果。

## 五篇文献的引用信息

Chen, Y., Kirshner, S. N., Ovchinnikov, A., Andiappan, M., & Jenkin, T. (2025). A manager and an AI walk into a bar: Does ChatGPT make biased decisions like we do? *Manufacturing & Service Operations Management, 27*(2), 354-368. [https://doi.org/10.1287/msom.2023.0279](https://doi.org/10.1287/msom.2023.0279)

Chen, Z.-S., Jiao, W.-C., Tsang, Y. P., Wu, C. H., & Wang, X.-J. (2026). Do LLMs keep mental accounts? Empirical evidence from hedonic framing, nonfungibility, and sunk cost sensitivity. *Group Decision and Negotiation, 35*, Article 61. [https://doi.org/10.1007/s10726-026-10017-w](https://doi.org/10.1007/s10726-026-10017-w)

Dell'Acqua, F., McFowland, E., III, Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science, 37*(2), 403-423. [https://doi.org/10.1287/orsc.2025.21838](https://doi.org/10.1287/orsc.2025.21838)

McAfee, R. P., Mialon, H. M., & Mialon, S. H. (2010). Do sunk costs matter? *Economic Inquiry, 48*(2), 323-336. [https://doi.org/10.1111/j.1465-7295.2008.00184.x](https://doi.org/10.1111/j.1465-7295.2008.00184.x)

Roth, S., Robbert, T., & Straus, L. (2015). On the sunk-cost effect in economic decision-making: A meta-analytic review. *Business Research, 8*, 99-138. [https://doi.org/10.1007/s40685-014-0014-8](https://doi.org/10.1007/s40685-014-0014-8)
