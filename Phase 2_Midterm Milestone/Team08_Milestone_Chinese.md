# 以知识状态为视角的大语言模型幻觉综述

南开大学密码与网络空间安全学院  
自然语言处理课程大作业 · 中期报告 · Track A（综述）· 第 08 组  
澎湃（2311688）、李浩桐（2312711）  
2023 级，信息安全与法学双学位  
指导教师 Qingkai Zeng  
2026 年 12 月 15 日

以下按英文报告顺序翻译。论文编号、图号和表号与英文版一致。

## 1 进展总结

我们已经完成四个研究问题的主要文献研读和综合分析。本文研究文本大语言模型在闭卷问答、检索增强生成（RAG）和长文本生成中的幻觉。证据集包括 2024–2026 年的 14 篇核心研究和 5 篇正式发表且经过同行评审的补充论文。配套文献矩阵记录每篇论文的研究问题、方法、发现、局限及其与本报告的关联。我们从证据来源、模型访问条件、额外计算开销和评估设置四方面比较方法。本阶段形成了更新后的分类框架、方法比较和评估指引。报告引用的数值结果均注明原始研究。

## 2 阶段成果

### 2.1 错误是什么，可能由什么导致（RQ1–RQ2）

**两种参照标准。** 事实性关注陈述是否符合可核验的世界知识。上下文忠实性关注陈述是否得到给定材料支持。Huang 等依照这两个维度组织幻觉类型。HalluLens 以输入和训练来源为参照来界定内在、外在幻觉［1，2］。RAGTruth 标注相对于给定材料的错误。FRANQ 为陈述分别标注事实性和忠实性［8，16］。例如，一份材料可能确认某博物馆的开馆年份，但没有提到所在地。模型在回答中补充地点时，这项信息缺少当前材料的支持，仍可通过独立来源核验。

**把知识状态作为待验证假设。** 我们保留 K1（缺少知识）、K2（知识错误）和 K3（知识未被使用）。HALoGEN 在语料库中追查特定错答的可能来源。MINTQA 在闭卷与检索设置下测试新出现和低频事实［4，19］。加入检索后答对，可能符合 K1，也可能符合 K3。在未新增外部材料的条件下，独立提问能引出正确答案，为 K3 提供更有针对性的证据［3，15］。稳定重复的错答值得进一步追查可能支持 K2 的来源。基于代理语料库作出的归因仍有待确认。若答错与弃答的得分相同，评分机制也可能鼓励模型猜测［5］。图 1 说明如何根据这些假设选择证据。

**图 1　分类框架 v2。** 知识状态标签是解释错误的假设，受控观察对不同假设的支持强度各异。箭头表示分析顺序。

| 研究问题 | 图中的内容 |
|---|---|
| RQ1　错在哪里 | **事实性**与可核验的世界事实对照。**上下文忠实性**与给定材料对照。 |
| RQ2　可能成因 | **K1 缺少知识**对应正确答案难以引出。**K2 知识错误**对应稳定错答及来源追查。**K3 知识未使用**对应换用一个独立提示能答对。 |
| RQ3　证据和行动 | **模型输出**可重复采样或分开核验。**内部状态**可用于估计风险或调整解码。**外部证据**可用于检索、核对和修订陈述。系统可标记待复核、依据证据修订或弃答，训练可以改变这一作答策略。 |
| RQ4　评估 | **短问答**区分正确、错误、未作答。**长回答**考查事实支持及信息覆盖。**RAG 陈述**分别看事实性和上下文支持。 |

### 2.2 哪些证据支持检测或缓解（RQ3）

表 1 区分检测方法可使用的证据和系统能采取的行动。访问条件决定哪些方法可以仅通过 API 使用，哪些还需要控制模型内部或训练。

**表 1　按证据、行动及使用条件对照代表方法**

| 路线 | 信号与行动 | 访问条件、成本与局限 |
|---|---|---|
| 基于输出的检测 | 语义熵将含义等价的生成结果归组，对不确定性排序［6］。 | 需要多次生成和蕴涵判断。若模型稳定重复同一个错误，语义熵仍可能较低。 |
| 基于内部信号的检测 | 隐藏状态探针预测短答正确性。ReDeEP 使用检索生成过程中模型内部的信号［7，17］。 | 需要访问隐藏状态或模型内部模块。两种方法预测的错误目标不同。 |
| RAG 风险评估 | FRANQ 根据上下文支持程度估计事实错误风险［8］。 | 需要检索材料和不确定性估计。所选估计器和校准方式会影响结果。 |
| 检索与修订 | Self-RAG 学习何时检索。CoVe 将核验问题与草稿分开处理［9，10］。 | Self-RAG 需要检索系统和经过训练的模型，CoVe 需要额外生成。修订效果取决于获得的证据。 |
| 解码干预 | DoLa 在生成时对比不同层的词元分布［11］。 | 需要访问中间层预测并控制解码。方法依赖模型已有知识。 |
| 弃答训练 | R-Tuning 利用指令数据学习在不确定时弃答。Zhou 等在时间相关问答中训练模型弃答［12，18］。 | 需要训练模型，使用强化学习的变体还需要设计奖励。要报告对作答覆盖率的影响。 |

**稳定的答案也可能是错误的。** Farquhar 等在 30 个模型—任务组合中报告，语义熵的平均 AUROC 为 0.790，词元序列熵为 0.691。他们也指出，语义熵对稳定重复的错误存在局限［6］。SAFE 拆分回答并逐条检索支持该陈述的证据［14］。即使重复采样给稳定陈述赋予较低的不确定性，外部核验仍可查证它。检索质量和陈述拆分方式决定核验能得到多强的证据。Huang 等的干预改变了 teacher forcing 条件下参考答案的似然，即预测每个词元时都提供正确前缀。自由生成的正确率是否随之改善，需要单独评价［7］。

**论文的实验设置限制了分数比较的结论。** Self-RAG 原文表 2 的人物传记任务中，Self-RAG 7B 的 FActScore 为 81.2，表中 CoVe 65B 基线为 71.2［9］。两者的模型规模、训练和检索条件不同。要单独估计检索对结果的贡献，需要固定其他条件。我们据此提出有条件的使用建议。有可靠的检索材料时可以据此修订。如果正确内容能通过独立提问引出，可以采用分开核验。在可用证据不足时，允许模型弃答。

### 2.3 如何判断方法有效（RQ4）

SimpleQA 将结果分为正确、错误和未作答［13］。假设两个系统在十道题中都答对八道，一个在其余两道题上答错，另一个在其余两道题上弃答。两者总准确率均为 80%，错答率分别为 20% 和 0%，作答覆盖率分别为 100% 和 80%。这个算例说明为什么应明确猜错的代价［5］。对于长回答，可记录每条陈述是否有证据，以及回答提供了多少相关事实。LongFact 提供问题，SAFE 的 F1@K 考虑目标支持事实数［14］。检索增强生成则分别报告事实性和上下文忠实性［8，16］。

## 3 目前困难

**成因归属。** 有限的提示可能未能引出模型本可回答的事实，已知语料库也可能含有模型在回答时未采用的事实。原论文提供时，我们记录提示、模型版本和可答对照。存在多个 K1–K3 解释的案例继续标为待判定。

**结果的可比性。** 短回答的精确匹配、陈述级事实核验和检测器的 AUROC 使用不同的结果变量与分母。我们在同一发表研究的具体设置内对比分数。在跨设置比较时，重点分析可访问的证据、计算开销和已知失效条件。

## 4 相对开题的调整

把开题的知识状态标签作为有明确证据要求的假设。开题的方法表给每一对知识状态和方法用一个勾选结果表示能否修正。修订后的比较分别记录证据来源、方法作用与已测试条件。我们补充了五篇主会论文，用于核对错误传播、检索增强生成的标注和检测、时间相关问题的弃答，以及新事实或长尾事实。

## 5 下一步

最终报告将先把比较扩展到约 15 种方法，并记录每种方法的评估任务和评估单位。随后完成方法选择指引，从能取得什么证据、具有什么模型访问条件、答错的代价有多大出发。提交前逐项核对定量结论的原始出处，并复核两类有待解释的情况，即来源不确定的稳定错误，以及检索材料和模型内部记忆之间的冲突。

## 6 个人贡献

**李浩桐（2312711）**负责定义、成因和检测方向的七篇核心论文综合分析，负责分类框架及其证据判定准则［1，2，4–8］。

**澎湃（2311688）**负责受控知识引出、缓解与评估方向的七篇核心论文综合分析，负责方法和基准的对比［3，9–14］。

两人共同负责对比矩阵、框架图和最终结论交叉核对。

**AI 使用说明。** 使用 ChatGPT（OpenAI）协助检索来源、综合文献、设计框架图、起草与润色。

## 参考文献

题名保留原文，方便逐项核对英文报告与正式发表页面。

1. L. Huang 等，*A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions*. ACM TOIS，2025。[DOI](https://doi.org/10.1145/3703155)
2. Y. Bang 等，*HalluLens: LLM Hallucination Benchmark*. ACL，2025。[原文](https://aclanthology.org/2025.acl-long.1176/)
3. A. Simhi 等，*Distinguishing Ignorance from Error in LLM Hallucinations*. arXiv，2024（2025 年修订）。[原文](https://arxiv.org/abs/2410.22071v2)
4. A. Ravichander 等，*HALoGEN: Fantastic LLM Hallucinations and Where to Find Them*. ACL，2025。[原文](https://aclanthology.org/2025.acl-long.71/)
5. A. T. Kalai 等，*Evaluating Large Language Models for Accuracy Incentivizes Hallucinations*. Nature，2026。[DOI](https://doi.org/10.1038/s41586-026-10549-w)
6. S. Farquhar 等，*Detecting Hallucinations in Large Language Models Using Semantic Entropy*. Nature，2024。[DOI](https://doi.org/10.1038/s41586-024-07421-0)
7. Z. Huang 等，*Uncovering the Knowledge Boundaries and Mechanistic “Knob” of LLMs*. Findings of EMNLP，2026。[原文](https://aclanthology.org/2026.findings-emnlp.1262/)
8. E. Fadeeva 等，*Faithfulness-Aware Uncertainty Quantification for Fact-Checking the Output of Retrieval-Augmented Generation*. Findings of ACL，2026。[原文](https://aclanthology.org/2026.findings-acl.338/)
9. A. Asai 等，*Self-RAG: Learning to Retrieve, Generate, and Critique Through Self-Reflection*. ICLR，2024。[原文](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf)
10. S. Dhuliawala 等，*Chain-of-Verification Reduces Hallucination in Large Language Models*. Findings of ACL，2024。[原文](https://aclanthology.org/2024.findings-acl.212/)
11. Y.-S. Chuang 等，*DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models*. ICLR，2024。[原文](https://proceedings.iclr.cc/paper_files/paper/2024/file/edc36117f795ca52a0cbf6a7b3882859-Paper-Conference.pdf)
12. H. Zhang 等，*R-Tuning: Instructing Large Language Models to Say ‘I Don’t Know’*. NAACL，2024。[原文](https://aclanthology.org/2024.naacl-long.394/)
13. Jason Wei 等，*Measuring Short-Form Factuality in Large Language Models*. arXiv，2024。[原文](https://arxiv.org/abs/2411.04368)
14. Jerry Wei 等，*Long-Form Factuality in Large Language Models*. NeurIPS，2024。[原文](https://proceedings.neurips.cc/paper_files/paper/2024/hash/937ae0e83eb08d2cb8627fe1def8c751-Abstract-Conference.html)
15. M. Zhang 等，*How Language Model Hallucinations Can Snowball*. ICML，2024。[原文](https://proceedings.mlr.press/v235/zhang24ay.html)
16. C. Niu 等，*RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models*. ACL，2024。[原文](https://aclanthology.org/2024.acl-long.585/)
17. Z. Sun 等，*ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability*. ICLR，2025。[原文](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7daf60e805e596c3bd1e843e72ea5560-Abstract-Conference.html)
18. X. Zhou 等，*When Silence Is Golden: Can LLMs Learn to Abstain in Temporal QA and Beyond?* ICLR，2026。[原文](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7718914dfe7d5a657bf6261b5f431021-Abstract-Conference.html)
19. J. He 等，*MINTQA: A Multi-Hop Question Answering Benchmark for Evaluating LLMs on New and Long-tail Knowledge*. ACL，2026。[原文](https://aclanthology.org/2026.acl-long.18/)
