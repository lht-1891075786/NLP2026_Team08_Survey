# 第 08 组期末综述 · 文献研读与对比矩阵

**主题**　以知识状态为视角的大语言模型幻觉  
**范围**　文本闭卷问答、检索增强生成（RAG）与长文本事实生成  
**证据截止日期**　2026 年 12 月 15 日

期末正文实际引用 **42 篇**论文，包括 2024 年 22 篇、2025 年 9 篇、2026 年 11 篇。沿用与期末纳入条件相符的 14 篇中期文献，新增 **28 篇**，其中 13 篇重点研读方法、实验设计、主结果和局限，15 篇按相同字段查阅正式出版页面和相应论文内容。按 CCF 第七版核对，A 类 24 篇、B 类 16 篇、另有 *Nature* 正式论文 2 篇。RAGChecker 和 ConflictBank 是 NeurIPS 正式发表的 Datasets and Benchmarks Track 全文，具体轨道在各条目中标明。中期使用的 Findings 或预印本笔记仍可从中期矩阵查阅。期末的结论以入选的正式研究为证据。[CCF 第七版正式说明](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml)

## 一、按研究问题比较

### RQ1　输出错在哪里，依据什么标记

| 研究方向 | 一致证据 | 定义差异或未决问题 | 期末报告的处理 |
|---|---|---|---|
| 世界事实与上下文 | 同一陈述可以符合世界事实而无当前材料支持，也可以忠实复述错误材料。 | Huang 的综述把事实性和忠实性分作大类。HalluLens 用模型训练或推理时接触的来源界定幻觉，另谈事实性。 | 以同一陈述分别记录事实状态和材料支持，注明参照来源及日期。［Huang，HalluLens，RAGTruth，RAGChecker］ |
| 整答、片段与原子陈述 | 整答标签适用于初筛，片段标注方便定位，拆分原子陈述能处理一段话中真假混合。 | 整答错误率与陈述错误率分母不同。拆分粒度和判分器改变结果。 | 每个数值旁注明单位。RAG 另记文本块级检索指标。［HALoGEN，RAGTruth，SAFE，RAGChecker］ |
| 证据冲突与未知 | 材料未提及和材料反驳是不同的情形。多来源互相矛盾时应保留各自支持关系。 | FactBench 的未决项有搜索和措辞原因。ConfRAG 的任务是解释来源分歧，开放世界事实还需权威来源裁决。 | 保持「未解决」状态，列明时间、来源和证据是否独立。假材料得到引用支持时仍可记为事实错。［FactBench，ConfRAG，ContextConflict］ |

### RQ2　错误由什么造成，哪些对照有鉴别力

| 研究方向 | 一致证据 | 分歧或未决问题 | 期末报告的处理 |
|---|---|---|---|
| K1 缺少知识 | 新事实、长尾事实和原模型很少答对的事实更值得单独评估。加可靠资料可能改善表现。 | SliCK 的 Unknown 是在规定提示和采样下未答对的标签。MINTQA 中检索、多跳推理和新旧知识一起影响表现。 | 保存受控提问结果。E₊ 能纠正错误时，同时保留 K1 与 K3，继续检查独立闭卷可答性。［Gekhman，MINTQA，Kalai］ |
| K2 知识错误 | 稳定错答可作为语料追查起点。错误或失效的事实可能从训练材料、检索材料或时间迁移出现。 | 代理语料中的共现提供来源线索。模型是否学到该结论、是否因该材料产生当前错答，需要额外识别。 | 分开记录错答重复性、语料覆盖、时间和干预证据。多个解释合理时保留待定。［HALoGEN，ConflictBank，Xu］ |
| K3 知识未使用 | 同一事实在独立问法与生成上下文中可能有不同表现，正确材料的位置也会影响使用。 | Snowballing 测的是能否识别先前解释里的错误，Lost in the Middle 测的是已给信息的位置。二者的输入干预和解释层次不同。 | 独立闭卷引出用于 K3 线索。已给检索证据却没有用好另标为上下文利用失败。［Snowballing，Lost in the Middle，PAM QA］ |
| 训练与作答策略 | 微调数据构成、训练时间和评分激励能改变回答。加入“不知道”选项也会改变弃答。 | 题目难度、检查的事实类型、微调配方、是否要求显式信心均影响解释。模型行为不能自动归约为单一知识状态。 | 用任务不变的对照估计知识可用性，用选项及代价对照测作答政策。［Gekhman，SciFactCheck，Ling，RiskEval，Kalai］ |

### RQ3　检测和缓解依赖什么证据

| 研究方向 | 一致证据 | 分歧或未决问题 | 期末报告的处理 |
|---|---|---|---|
| 输出和概率检测 | 同题多样本的语义变化、单次输出的概率序列都能提供风险信号。 | 输出分歧对反复猜同一错误的情形不敏感。HALT 同时有固定参考文本评分和自由生成评估，迁移结果须按条件区分。 | 将分数用于排序或经校准后筛选，同时用独立事实证据核对稳定争议。［Farquhar，HALT，Xiong，Yona］ |
| 内部状态检测或解码 | 内部激活、注意力和词元分布能用于检测或干预。 | 白盒检测、辅助模型打分和生成时改变词元分布要求不同权限，预测风险和干预纠错是不同结果。 | 按方式分列。对迁移说明模型、任务和可见信号。［LLM-Check，ReDeEP，DoLa，AdaCAD，CoCoA］ |
| 按需检索与局部出处 | 找到可用材料有助于长尾事实和复杂问答。局部出处能定位每条陈述的依据。 | 自我评估标记、复杂度路由和提前选取证据分别解决不同的工作。来源可靠性和金标准覆盖仍可能不足。 | 固定生成器比较检索，固定检索比较使用。核对引用材料确实支持对应陈述。［Self-RAG，Adaptive-RAG，Attribute First］ |
| 修订与独立核验 | 独立核查或查证外部资料可以修复部分可定位的错误。 | ChatProtect 检测内部矛盾。SAFE 是核验流程，FactCorrector 是修订流程，精确率提高可能来自改正或删除。 | 同报纠正、删除、保留的正确陈述及新增错误。［ChatProtect，SAFE，FactCorrector］ |
| 冲突下调用参数知识 | 可信的指定材料需要被使用，误导性的材料需要核查或抵抗。 | ParamMute 在要求遵循指定上下文时抑制部分模型记忆。Knowledgeable-R1 在有误导材料时保留模型知识的作用。目标不同使干预方向不同。 | 固定问题和模型，排列 E₀、E₊、E₋、E±。分别报告事实正确、支持来源和是否识别冲突。［ParamMute，Knowledgeable-R1，RGB，CARE，ConfRAG］ |
| 弃答 | 证据不足时允许弃答有助于控制错误率。 | 训练的弃答行为受题目可答性、错误代价和提示格式影响，覆盖率下降可以产生表面上的风险下降。 | 在同一覆盖率下比较选择性风险，报告误弃答、成本函数和校准。［R-Tuning，Temporal QA，Ling，RiskEval］ |

### RQ4　评价能否支持横向比较

| 任务 | 应报告的指标 | 分歧或未决问题 | 可比设计 |
|---|---|---|---|
| 短问答 | 正确、错误、弃答数量，作答覆盖率、选择性风险及错误惩罚 | 高准确率激励猜测。排序好、校准好和策略随风险适当调整属于不同能力。 | 固定题和可答性，报告风险—覆盖曲线和选项格式。在 \(\lambda\) 惩罚下比较实际决策与分数阈值。［Kalai，HalluLens，Xiong，RiskEval］ |
| 长回答 | 原子陈述受支持、被反驳、未核实比例，支持事实数或参考事实覆盖，保留与删除 | 原子切分、搜索时点、未决项权重、精确率与覆盖的取舍均能改变排名。 | 同切分与分母配对，复核未决事实并按问题聚类估计不确定性。［LongFact/SAFE，FactBench，FactCorrector］ |
| RAG | 材料覆盖、利用、冲突时的证据选择，独立事实性与忠实性 | 对可靠材料的高服从率有用。对误导材料的高服从率会使事实性恶化。 | 做检索与生成的单因素对照，列证据可靠性和同源重复，单报有效输出率。［RAGChecker，ARES，RGB，ConfRAG］ |

## 二、可直接回查的定量比较

表内每一行限于指定论文的原始实验。各行的指标、样本单位和处理条件不同。

| 正式论文 | 原始设置与对照 | 原文位置 | 可以据此判断什么 |
|---|---|---|---|
| Farquhar 等 | 30 个模型—任务组合，语义熵与词元序列熵的平均 AUROC 分别为 0.790、0.691。 | Fig. 2，Results | 按语义归组对原文的错答检测有贡献。稳定错答仍可能低熵。 |
| Shapiro 等，HALT | HUB，Llama 3.1-8B 的 teacher-forced 概率。双向 GRU 总体 macro-F1 0.670，使用聚合统计的逻辑回归 0.430。 | Table 1、§4.1、§4.6 | 该数据和评分协议下，词元概率序列提供额外区分信号。自由生成和跨模型使用需分别验证。 |
| Huang 等，ParamMute | CoFaithfulQA 的 HotPotQA 子集。普通 RAG 与 ParamMute 的 ConR 为 60.34、71.06，MemR 为 13.88、6.17。TriviaQA 的 ConR 为 61.80、60.89。 | Table 2 | 主要结果是对指定上下文的遵循变化，效果会随数据集而变。 |
| Lin 等，Knowledgeable-R1 | Qwen2.5-7B-Instruct 错误材料单跳切片。普通 RAG 11.31%，Knowledgeable-R1 29.40%，仅给问题 32.31%。正确材料切片中普通 RAG 74.35%，Knowledgeable-R1 80.90%。 | Table 2，§4.2.1 | 在该协议下，减少误导材料的影响与保持使用正确材料的能力可以同时评价。 |
| Carnerero-Cano 等，FactCorrector | VELI5 中 Llama-3.3-70B 的平均事实精确率，修订前 0.78，修订后 0.97。 | Table 3，§6.4 | 在原论文核验流程下，修订后的支持比例提高。还要结合事实覆盖与删减情况。 |
| Yuan 等，ConfRAG | 按可用输出算的答案分组 NMI。GPT-4.1 0.466，人工档案子集 0.691，同时报告有效分组率。 | Table 2，§4.1–4.3 | 真实来源分歧对分组和解释都有挑战。预先给定组数、预采检索文档和人工子集界定了实验范围。 |
| Ru 等，RAGChecker | 280 个人工成对评估的样例，在总体评价上的 Pearson 相关系数为 0.6193，表列最强对照为 0.4831。 | Table 2，§4.2 | 在其元评价样本中，分项诊断得到与人工较一致的总体评价。检索、生成与人工标注配置共同约束可推广性。 |

## 三、代表方法对比

| 方法 | 需要的证据 | 作用位置 | 优势与适用条件 | 额外工作与局限 |
|---|---|---|---|---|
| 语言化信心 | 回答中的置信度或措辞 | 输出后估计风险 | 可用于只开放文本的模型 | 需固定提示，分开检查校准和排序 |
| 语义熵 | 多次生成与语义等价 | 输出后检测 | 可观察语义不稳定 | 多次调用与归组，稳定错答可能低熵 |
| LLM-Check | 单份生成及内部或辅助模型信号 | 输出后检测 | 可减少多样本开销 | 需要内部访问或验证辅助模型迁移 |
| HALT | 候选词元概率序列 | 输出后句级检测 | 区分局部不确定性变化和单个平均值 | 词元概率接口、训练数据与异模型验证 |
| ReDeEP | 参数知识和材料使用的内部特征 | 检测及诊断 | 为 RAG 忠实性提供内部证据 | 依赖模型组件和标注目标 |
| Self-RAG | 检索材料和反思标记 | 检索、生成与筛选 | 可根据需要动态检索 | 需要训练生成器和检索器 |
| Adaptive-RAG | 问题复杂度和检索模块 | 检索前路由 | 简单与复杂样本用不同预算 | 分类误差与推理时延 |
| Attribute First | 检索片段及局部证据选择 | 生成前选择来源 | 改善出处可追溯性 | 仍需核查来源是否正确、是否遗漏关键资料 |
| ChatProtect | 原回答的两项矛盾陈述 | 输出后提示核验和修订 | 黑盒可用，能定位内部矛盾 | 一致的错误需要外部查证 |
| FactCorrector | 陈述与检索材料之间的蕴涵、矛盾关系 | 后置修订 | 能根据证据定位并修改稳定错答 | 搜索和迭代成本，检查删除与覆盖 |
| DoLa | 不同深度的词元分布 | 解码时 | 可改善模型已有知识的利用 | 需访问层级输出并按任务选层 |
| AdaCAD | 有无上下文的条件分布分歧 | 解码时 | 可按冲突程度调节对比 | 需要额外预测，冲突强度不是信源可靠性标签 |
| CoCoA | 上下文依赖、参数信心等信号 | 解码时 | 动态平衡两类信息 | 依赖解码访问以及数据条件 |
| CARE | 上下文评估器和软提示 | 生成前与微调 | 可降低受误导材料影响的机会 | 需训练及测试信源评估偏差 |
| ParamMute | 指定的前馈激活及上下文 | 生成时内部干预 | 任务指定可靠上下文时提高遵循 | 白盒访问，可能削弱有用的参数知识 |
| Knowledgeable-R1 | 有无检索的成对回答、强化学习奖励 | 训练生成策略 | 适合抵抗错误、冲突或无关材料 | 需要奖励和成对生成，研究中的材料由数据集给定 |
| R-Tuning | 估计可答性构造监督信号 | 训练作答策略 | 适合建立拒绝猜测机制 | 控制误弃答与覆盖率减少 |
| 时间问答弃答训练 | 时间推理样例及弃答奖励 | 监督训练与强化学习 | 可把时间线推理和弃答结合 | 奖励依赖任务，迁移到其他问答需再验证 |


## 四、新增论文重点研读（13 篇）

### 01　SliCK 与微调中的新知识 · Zorik Gekhman 等（2024，EMNLP（CCF B））

*Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?*

- **研究问题**　监督微调中加入基础模型很少能答对的事实，会怎样影响未见测试题的事实正确率？训练时长是否改变这一关系？
- **方法**　用十组四样例提示和贪心、采样输出估计目标回答的可引出性，分为 HighlyKnown、MaybeKnown、WeaklyKnown、Unknown。控制训练集大小，系统改变 Unknown 比例和训练轮数。另将完整训练集与过滤掉 Unknown 的成对训练集进行比较。
- **核心发现**　更多 Unknown 样本对应更大的测试正确率下降，训练到收敛时尤其明显。保留已知样本基数的消融显示，下降涉及未知样本本身的影响，与已知样本减少可以区分。
- **局限**　Unknown 是闭卷提示、采样与精确匹配共同产生的行为标签。训练基座、问题与关系的分布、训练时长和微调配方都限制了外推。该设计用闭卷任务的测试准确率作事实性代理。
- **与报告的关联**　RQ2，RQ3。用于定义 K1 的操作含义，支持以可引出性分层评估微调。分析时区分‘模型答不出来’和‘模型训练中从未接触’。 [原文及定位 · §§3–6，Fig. 2–4，Limitations](https://aclanthology.org/2024.emnlp-main.444/)

### 02　Lost in the Middle · Nelson F. Liu 等（2024，TACL（CCF B））

*Lost in the Middle: How Language Models Use Long Contexts*

- **研究问题**　模型虽能接收长上下文，但对正确材料位于不同位置是否同样敏感？
- **方法**　在多文档问答中改变相关文档位置及文档数，并通过合成键值检索分开观察定位信息的能力。相关信息的内容和问题保持稳定时，比较位置改变带来的差异。
- **核心发现**　许多测试模型呈现开头和结尾表现较好、中间较差的模式。模型可容纳更多词元与在所有位置都能利用信息是不同的测量结果。
- **局限**　实验用规定数量的干扰文档、问题及模型版本。位置敏感性并非跨模型、长度和所有任务恒定。把答案包含在材料中只能说明材料可用，还需检查生成是否利用。
- **与报告的关联**　RQ2，RQ4。为 E₊ 仍失败后的位置对照提供依据。与闭卷 K3 分列，明确这是推理时已有外部证据的利用问题。 [原文及定位 · §§2–4，Fig. 3–5，key–value retrieval](https://aclanthology.org/2024.tacl-1.9/)

### 03　黑盒信心引出 · Miao Xiong 等（2024，ICLR（CCF A））

*Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs*

- **研究问题**　只用模型输出时，怎样引出有助于校准和预测答错的信号？
- **方法**　将方法拆成信心提示、重复回答的采样方式和答案一致性聚合。用校准误差、Brier 分数、AUROC 等比较不同问题类型和模型，并分别研究直接表达的数值信心与多次答案的聚合。
- **核心发现**　直接信心往往表现出过度自信。多次回答的一致性和合适的聚合有助于改进部分任务上的风险评估。校准与错误排序的改进幅度随设置不同。
- **局限**　多次采样带来额外调用。实验含格式较明确的短答和推理任务。多答案、长文本、模型更新或不同问法需要重新核验。
- **与报告的关联**　RQ3，RQ4。提供只能经文本 API 访问模型的检测路线。和 RiskEval 对照可说明概率质量及其是否用于决策是两步。 [原文及定位 · §§3–6，Tables 2–4，Limitations and Future Work](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)

### 04　HALT 词元概率时间序列 · Ahmad Shapiro 等（2026，EMNLP（CCF B））

*HALT: Hallucination Assessment via Log-probs as Time series*

- **研究问题**　单次回答中，候选词元概率随位置变化的信息能否比压缩成一个统计量更好地识别错误？
- **方法**　读取逐时刻 top-k 对数概率，结合选择词元概率、熵、排名等特征，使用双向 GRU 处理序列。在 HUB 中对比聚合统计与多个时序模型，另做跨模型及自由生成检测。
- **核心发现**　原文 Table 1 中，以 Llama 3.1-8B 的概率评分时，双向 GRU 总体 macro-F1 为 0.670，聚合统计逻辑回归为 0.430。将同一已训练检测器直接用到另一个模型的概率时，结果下降。
- **局限**　表中主要架构对照使用 teacher forcing 获得输入概率。自由生成评估另有设置。仅开放文本的 API 缺少输入特征，换模型校准及性能都应复核。
- **与报告的关联**　RQ3，RQ4。将检测划分为只读文本、可读词元概率及可读隐藏状态三档。支持在报告中注明实际输入概率的产生过程。 [原文及定位 · §§3–4.6，Tables 1、4、6，Limitations](https://aclanthology.org/2026.emnlp-main.399/)

### 05　RAGChecker 组件诊断 · Dongyu Ru 等（2024，NeurIPS Datasets and Benchmarks（A））

*RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation*

- **研究问题**　能否分别检测检索覆盖不足、生成没有使用证据、以及生成采用噪声证据？
- **方法**　把模型回答、参考答案及检索材料拆成陈述或文本块，用蕴涵关系定义上下游指标。检索端看参考事实召回和文本块精确率，生成端看忠实性、材料利用及噪声敏感性。用人工成对评价检查指标。
- **核心发现**　Table 2 的 280 个比较中，总体 Pearson 相关系数为 0.6193，表列最强对照为 0.4831。指标能揭示同一总体正确率下不同组件的问题。
- **局限**　核验依赖陈述抽取器、蕴涵判定器和参考答案覆盖。人工样本、任务家族及系统范围影响相关系数，报告展示的总体关系不能自动迁移到新场景。
- **与报告的关联**　RQ1，RQ4。提供 RQ4 的检索—生成拆分。把材料遵循、正确性、使用证据和随噪声答错区分开。 [原文及定位 · §§3.2–4.3，Tables 2–3，Appendix B](https://proceedings.neurips.cc/paper_files/paper/2024/hash/27245589131d17368cccdfa990cbf16e-Abstract-Datasets_and_Benchmarks_Track.html)

### 06　FactBench 和 VERIFY · Farima Fatahi Bayat 等（2025，ACL（CCF A））

*FactBench: A Dynamic Benchmark for In-the-Wild Language Model Factuality Evaluation*

- **研究问题**　怎样用真实交互场景的问题和可更新的难度层级评估开放式长回答的事实性？
- **方法**　从真实交互问题筛选开放式查询，构建覆盖 150 个主题、约 1,000 条提示的分层测试。VERIFY 拆分回答，检索证据后区分支持、不支持和无法裁决，计分可为未决项指定权重。
- **核心发现**　不同模型的事实性、未决陈述比例与弃答表现随难度层级变化。原文还抽样核对了未决项，显示其中包含会被人工进一步裁决的事实。
- **局限**　测试依赖来源、难度定义、评价时点和核验器。无法裁决可能来自搜索欠缺、措辞主观或证据相互冲突。改变其权重可改变聚合指标。
- **与报告的关联**　RQ1，RQ4。支持独立保留未核实标签和数据集版本。和 SAFE 的事实数目标、RAGTruth 的材料相对标注对照。 [原文及定位 · §§3–6，Eq. 1，Fig. 3–5，Table 4](https://aclanthology.org/2025.acl-long.1587/)

### 07　ParamMute 抑制前馈激活 · Pengcheng Huang 等（2025，NeurIPS（CCF A））

*ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation*

- **研究问题**　对题目规定应采用的检索材料，能否抑制导致模型依赖先前记忆的前馈网络成分？
- **方法**　识别不忠实回答时异常活跃的中深层前馈网络，定向抑制其激活。在构建的 CoFaithfulQA 和另一数据集上报告上下文目标与模型记忆目标的匹配率。
- **核心发现**　CoFaithfulQA HotPotQA 子集的 ConR 从 60.34 到 71.06，MemR 从 13.88 到 6.17。TriviaQA 子集的 ConR 从 61.80 到 60.89，显示收益会随样本和任务变化。
- **局限**　要求白盒访问。实验按指定上下文答案计分，无法据这一分数直接断定采用现实来源时总能改变事实正确性。材料不可靠时，削弱参数知识也可能移除有用信号。
- **与报告的关联**　RQ2，RQ3。与 Knowledgeable-R1 成对比较，说明任务以谁为参照及材料是否可靠，会改变适合的干预。 [原文及定位 · §§2–6，Tables 2–3，Limitations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/90d1e515d74686ad148b469a3cecbbaa-Abstract-Conference.html)

### 08　Knowledgeable-R1 抵抗检索干扰 · Chenyu Lin 等（2026，ICLR（CCF A））

*Resisting Contextual Interference in RAG via Parametric-Knowledge Reinforcement*

- **研究问题**　能否在保留正确材料带来的收益时，减少错误或无关材料引起的错答？
- **方法**　对有检索和只有问题的回答进行成对采样，按回答结果比较两种解码各自及跨条件的优势，使用强化学习。对照正确、错误、冲突、无关、部分无关五种上下文。
- **核心发现**　原文 Table 2 的 Qwen2.5-7B-Instruct 单跳错误材料条件下，普通 RAG 为 11.31%，本法为 29.40%，仅给题目为 32.31%。正确材料条件下，本法为 80.90%，普通 RAG 为 74.35%。
- **局限**　论文采用数据集提供的材料，固定段落顺序，不重新运行真实检索器。训练依赖成对回答和结果奖励。准确率受原始模型在无检索时可答性约束。
- **与报告的关联**　RQ2，RQ3。支撑 E₀、E₊、E₋、E± 的对照。和 ParamMute 的表对读时分别注明原文的事实正确率和指定材料答案率。 [原文及定位 · §§3–4.2，Tables 2–4，§4.1.3](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4dbcd4ba82866fdefc7ea0d15e9a72f2-Abstract-Conference.html)

### 09　提示结构诱发的弃答 · Zipeng Ling 等（2026，EMNLP（CCF B））

*LLM Abstention Can Be a Prompt Artifact, in Addition to Genuine Uncertainty*

- **研究问题**　模型选择“不知道”时，观察到的弃答有多少可能由选项格式触发？
- **方法**　在固定问题上比较有无 Unknown 选项，替换第三项为随机词或非弃答选项，分析中间层和最终输出变化，比较基础、指令微调模型及多个采样条件。
- **核心发现**　多项对照发现，增加一个结构性选项可使模型在原本能够给出答案的样本上更多弃答。干预也揭示晚层输出可能覆盖已有答案倾向。
- **局限**　主要证据来自设置明确的选择题及受控选项。不能用观测到的增加比例直接估计所有自由问答的弃答成因。
- **与报告的关联**　RQ2，RQ4。说明弃答行为受提问设置影响。评价时控制选项和呈现顺序，并单报可答题的误弃答。 [原文及定位 · §§3–5，Fig. 2，Table 1，Limitations](https://aclanthology.org/2026.emnlp-main.549/)

### 10　RiskEval 口头信心与风险决策 · Jiawei Wang 等（2026，EMNLP（CCF B））

*Are LLM Decisions Faithful to Verbal Confidence?*

- **研究问题**　模型能否按自己的置信度和显式错答成本，改变是否作答的策略？
- **方法**　在相同问题上改变错答惩罚，记录语言化信心、是否答题和准确率。比较模型原生决策与把同一信心输入显式效用阈值的决策，并报告校准、策略一致性和归一化效用。
- **核心发现**　多模型在高惩罚下的策略一致性偏低，外部阈值在原文测试中改善了效用。单独在提示里要求模型用信心决定是否回答，整体改变有限。
- **局限**　效用依赖奖励和惩罚的设定，外部阈值依赖信心估计。测试任务和模型版本界定结论，额外的人类偏好或真实部署约束需独立验证。
- **与报告的关联**　RQ3，RQ4。支持把置信度排序、校准和是否服从风险阈值分开比较。正文给出可复算的 p > λ/(1+λ) 与作答算例。 [原文及定位 · §§2–3，Fig. 2、4、8，Table 1](https://aclanthology.org/2026.emnlp-main.759/)

### 11　ConfRAG 网页分歧推理 · Yizhen Yuan 等（2026，ACL（CCF A））

*Benchmarking LLM’s Capability in Reasoning over Conflicting Web References*

- **研究问题**　面对现实网页来源的多个不同答案，模型能否按相容立场分组并准确说明每组理由？
- **方法**　收集争议问题及页面，提取答案和理由并构建人机核对的聚类标注。提供固定文档子集及目标组数，评价答案分组归一化互信息、立场覆盖、理由覆盖及输出分组是否合法。
- **核心发现**　Table 2 的 GPT-4.1 分组 NMI 为 0.466，人工评价子集报告 0.691。论文另报有效划分率，表明结构合规与识别出全部立场是两个评价维度。
- **局限**　实际检索流程被冻结，实验还提供组数。理由匹配和分组有效性会影响分母。语料为选定主题的英文网页。
- **与报告的关联**　RQ1，RQ3，RQ4。把‘发现来源彼此有分歧’作为独立能力。用于 E± 条件，提示报告来源和可核查的分歧，而非只输出一个答案。 [原文及定位 · §§3.2–4.4，Fig. 2，Table 2，Limitations](https://aclanthology.org/2026.acl-long.11/)

### 12　FactCorrector 外部核查后修订 · Javier Carnerero-Cano 等（2026，ACL（CCF A））

*FactCorrector: A Graph-Inspired Approach to Long-Form Factuality Correction of Large Language Models*

- **研究问题**　能否借助多个证据片段间的关系改进长文本修订，同时检查信息覆盖？
- **方法**　拆分原子陈述，检索相关材料，建立包含蕴涵和矛盾关系的图，估计陈述真假或未核实状态。把错误及相关材料交给修订模型，按事实精确率是否提高决定是否继续。
- **核心发现**　原文 Table 3 的 VELI5 数据上，Llama-3.3-70B 的平均事实精确率从 0.78 到 0.97。Table 2 与其他数据集也列出事实覆盖等指标，表现因修订模型和指标变化。
- **局限**　验证模型和修订流程可能共享判断偏差，检索不足也会造成误删。通过精确率阈值筛选修订时，应同时核查有用陈述是否被保留。
- **与报告的关联**　RQ3，RQ4。给出可核验的后置修订实例。与 SAFE 对照区分评价与编辑，并将修订得分分解为纠正、删除与保留。 [原文及定位 · §§3–6.4，Fig. 1，Algorithm 1，Tables 2–3，Limitations](https://aclanthology.org/2026.acl-long.2147/)

### 13　RGB 检索增强生成基准 · Jiawei Chen 等（2024，AAAI（CCF A））

*Benchmarking Large Language Models in Retrieval-Augmented Generation*

- **研究问题**　检索给出材料后，模型在噪声、缺少证据、多文档推理和存在错误材料时分别会怎样？
- **方法**　构造噪声鲁棒性、正确拒绝、信息整合和反事实鲁棒性四类测试。按是否有相关材料和不同噪声比例改变输入，在中英任务中对照模型。
- **核心发现**　论文发现不同模型在抗噪、有效拒答、整合和反事实等能力上的强弱不一。提供含答案文本后，干扰与错误资料仍能改变结果。
- **局限**　构造材料和固定数据集与实际检索系统的分布有差别。任务目标各不相同，单一 RAG 准确率难以概括这些差异。
- **与报告的关联**　RQ2，RQ3，RQ4。作为期末受控证据替换设计的外部基准实例。将‘检索系统找不到’和‘生成器用错材料’拆开。 [原文及定位 · §§3–4，Tables 1、3、5，counterfactual robustness](https://ojs.aaai.org/index.php/AAAI/article/view/29728)

## 五、新增论文结构化略读（15 篇）

### 14　知识冲突综述 · Rongwu Xu 等（2024，EMNLP（CCF B））

*Knowledge Conflicts for LLMs: A Survey*

- **研究问题**　上下文与模型记忆之间、不同上下文之间、模型内不同记忆之间，会发生哪些知识冲突？
- **方法**　按 context–memory、inter-context、intra-memory 分类，归纳成因、表现和缓解方法。
- **核心发现**　冲突位置和正确答案所依赖的信息源决定评估及处理方式。单独评估外部材料遵循只覆盖部分场景。
- **局限**　综述分类用于组织现象，具体方法的能力还需在同一资料质量和任务设置下对照。
- **与报告的关联**　RQ1，RQ2，RQ3。为第 5 节的冲突分类和独立记录来源分歧提供起点。 [原文及定位 · §§2–5，Main taxonomy](https://aclanthology.org/2024.emnlp-main.486/)

### 15　PAM QA 位置无关训练 · Junqing He 等（2024，ACL（CCF A））

*Never Lost in the Middle: Mastering Long-Context Question Answering with Position-Agnostic Decompositional Training*

- **研究问题**　是否可以通过训练减弱长上下文中正确文档位置引起的表现差异？
- **方法**　用位置无关的多步问答任务训练模型，使其搜索、反思并整合长上下文信息，对照重排后的文档组合。
- **核心发现**　在所测多文档问答和段落检索场景，重排时的位置敏感性可以通过训练缓解。
- **局限**　合成训练样例、任务设置和模型配置限制外推。内容可靠性和内容位置是不同变量。
- **与报告的关联**　RQ2，RQ3。与 Lost in the Middle 组合，为‘材料在场但未使用’给出观察与干预实例。 [原文及定位 · Method，Experiments](https://aclanthology.org/2024.acl-long.736/)

### 16　语言化不确定性的忠实度 · Gal Yona 等（2024，EMNLP（CCF B））

*Can Large Language Models Faithfully Express Their Intrinsic Uncertainty in Words?*

- **研究问题**　模型措辞中的确定程度，是否忠实反映其生成分布中对所说陈述的信心？
- **方法**　把语言表达的确定度与可观测的内在生成信心配对，构造同时惩罚过度确定和过度保留的例级指标。
- **核心发现**　受测模型在多个知识密集问答中，语言化不确定性与内部生成倾向存在差异。
- **局限**　指标依赖答案候选、对信心表达的量化和题型。生成分布中的倾向与经外部事实核验的正确率需要分别定义。
- **与报告的关联**　RQ3，RQ4。支持把‘语言怎么说’、‘分数怎么校准’和‘是否作答’分别记录。 [原文及定位 · Definitions，Experiments](https://aclanthology.org/2024.emnlp-main.443/)

### 17　LLM-Check 单次生成检测 · Gaurang Sriramanan 等（2024，NeurIPS（CCF A））

*LLM-Check: Investigating Detection of Hallucinations in Large Language Models*

- **研究问题**　只有一份回答时，能否用模型内部信号或辅助模型识别事实或材料相关错误？
- **方法**　分析注意力、隐藏状态和输出概率。对白盒及借助辅助模型的黑盒设定分别实验，有材料时另用参照文本。
- **核心发现**　相对依赖多次生成的基线，若干设置下检测更省计算并保持有效结果。是否需要有真值材料随所用版本变化。
- **局限**　辅助模型的分布差异及原模型内部访问影响可迁移性，检测器只产生风险判断。
- **与报告的关联**　RQ3。与 HALT 对照数据权限和输入信号。把‘响应已生成、仅有一份’作为单独使用条件。 [原文及定位 · §§3–5，Tables 2–4](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3c1e1fdf305195cd620c118aaa9717ad-Abstract-Conference.html)

### 18　ChatProtect 自我矛盾核查 · Niels Mündler 等（2024，ICLR（CCF A））

*Self-contradictory Hallucinations of Large Language Models: Evaluation, Detection and Mitigation*

- **研究问题**　黑盒语言模型生成的一份文本中，能否定位并修复互相矛盾的句子？
- **方法**　诱发开放式文本中的矛盾，用提示式模型定位冲突句并迭代修订，另在短问答中检查适用性。
- **核心发现**　若干测试设置中可检出并减轻内部矛盾，修订阶段还衡量流畅性与信息保留。
- **局限**　矛盾减少可以使文本更一致，一致陈述在现实中仍可为假。诱发方法和检查模型影响检测分布。
- **与报告的关联**　RQ3。作为无需外部检索的核验路线，与外部事实查证和 K3 的独立引出证据分开。 [原文及定位 · §§3–6，Tables 2–5](https://proceedings.iclr.cc/paper_files/paper/2024/hash/b0d4b9d3dc41b36cad1d36ddd27858ab-Abstract-Conference.html)

### 19　Adaptive-RAG 检索路由 · Soyeong Jeong 等（2024，NAACL（CCF B））

*Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity*

- **研究问题**　怎样按问题复杂度选择无需检索、单步检索或迭代检索？
- **方法**　训练小分类器预测问题复杂度，利用自动产生的监督信号给不同问题分配检索策略。
- **核心发现**　在原论文的单跳和多跳 QA 对照中，适配检索可平衡性能和开销。
- **局限**　分类标签和策略集合依赖已有 QA 系统与数据的构成，错误路由可影响检索覆盖。
- **与报告的关联**　RQ3。说明按需检索还涉及预算的选择，与 Self-RAG 的生成过程反思标记区别记录。 [原文及定位 · Method，Experiments](https://aclanthology.org/2024.naacl-long.389/)

### 20　Attribute First 局部出处 · Aviv Slobodkin 等（2024，ACL（CCF A））

*Attribute First, then Generate: Locally-attributable Grounded Text Generation*

- **研究问题**　先找能支持一小段回答的文本，再写答案，能否提高局部可归因性？
- **方法**　先选取相关证据范围，按局部内容生成并将答案片段与来源对齐，使用人工和自动评价检查支持。
- **核心发现**　所测生成场景中，先做归因可提高证据粒度和出处的可追溯性。
- **局限**　证据选得准和信源本身可靠是两个条件。证据筛选还可能漏掉长答中的关键事实。
- **与报告的关联**　RQ3，RQ4。让 RAG 评价从‘有引用’推进到‘哪条陈述由哪段材料支持’。 [原文及定位 · Method，Evaluation，Limitations](https://aclanthology.org/2024.acl-long.182/)

### 21　ARES 自动 RAG 评价 · Jon Saad-Falcon 等（2024，NAACL（CCF B））

*ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems*

- **研究问题**　怎样用少量人工数据辅助评估 RAG 的材料相关性、忠实性和回答相关性？
- **方法**　基于合成数据训练轻量评价模型，分别做三个目标的判定，借助预测辅助推断和人工标注估计系统效果。
- **核心发现**　原论文报告了在所测系统上的有效评价及置信区间，人工校准样本能帮助约束自动评价误差。
- **局限**　合成训练数据与部署样本的差异会影响评价。材料忠实性和答案事实性必须用合适的标注标准。
- **与报告的关联**　RQ4。与 RAGChecker、RAGTruth 对照，说明如何引入小规模人工审核及明确各评价目标。 [原文及定位 · §§3–5，Prediction-Powered Inference](https://aclanthology.org/2024.naacl-long.20/)

### 22　ConflictBank 知识冲突基准 · Zhaochen Su 等（2024，NeurIPS Datasets and Benchmarks（A））

*ConflictBank: A Benchmark for Evaluating the Influence of Knowledge Conflicts in LLMs*

- **研究问题**　怎样分别观察检索材料中的冲突、模型知识内部的冲突，以及二者之间的相互作用？
- **方法**　构建包含时间、语义差异和错误信息的陈述—证据对及问答，采用多种受控实验切换证据与知识条件。
- **核心发现**　不同类型冲突、模型规模和错信息进入环节对应不同影响，单一处理策略难覆盖各类冲突。
- **局限**　构造样本与真实检索中的错误分布不同，生成证据和过滤流程也限制覆盖。正式发表轨道为 NeurIPS Datasets and Benchmarks。
- **与报告的关联**　RQ2，RQ4。用于分类 K2 来源及 RAG 条件下的跨信源冲突，补充真实网页的 ConfRAG。 [原文及定位 · §§2–3，Dataset Construction](https://proceedings.neurips.cc/paper_files/paper/2024/hash/baf4b960d118f838ad0b2c08247a9ebe-Abstract-Datasets_and_Benchmarks_Track.html)

### 23　AdaCAD 适应性对比解码 · Han Wang 等（2025，NAACL（CCF B））

*AdaCAD: Adaptively Decoding to Balance Conflicts between Contextual and Parametric Knowledge*

- **研究问题**　有无上下文的回答分布分歧不一样时，如何按样本调节解码偏向？
- **方法**　根据有上下文与无上下文预测分布之间的 Jensen–Shannon 散度为对比解码定权。
- **核心发现**　论文在特定 QA 和摘要数据报告动态调整相对固定调整的改善，低冲突时可缓和过度调整。
- **局限**　需要额外分布估计。分布分歧度反映模型偏好变化，材料究竟是否可靠仍需单独检查。
- **与报告的关联**　RQ3。与 CoCoA、DoLa 一起说明解码控制的证据、访问要求和不同目标。 [原文及定位 · Adaptive Contrastive Decoding，Experiments](https://aclanthology.org/2025.naacl-long.581/)

### 24　CARE 上下文评估软提示 · Eunseong Choi 等（2025，EMNLP（CCF B））

*Conflict-Aware Soft Prompting for Retrieval-Augmented Generation*

- **研究问题**　当错误的检索内容与可信的参数知识冲突时，能否学习区分上下文的可靠性？
- **方法**　用上下文评估器将材料编码成紧凑表征，通过有支持与误导材料构造软提示训练，指导模型使用更可靠的来源。
- **核心发现**　在论文所用 QA 和事实核查基准上，冲突设置的结果得到改善。
- **局限**　依赖训练中所见的材料类型和评估器，需检查可信新证据能否顺利覆盖过时参数知识。
- **与报告的关联**　RQ3。属于判断材料可靠性后再引导生成的路线，与直接抑制 FFN 及联合解码奖励分列。 [原文及定位 · Approach，Results，Limitations](https://aclanthology.org/2025.emnlp-main.1371/)

### 25　CoCoA 信心和上下文对比解码 · Anant Khandelwal 等（2025，EMNLP（CCF B））

*CoCoA: Confidence- and Context-Aware Adaptive Decoding for Resolving Knowledge Conflicts in Large Language Models*

- **研究问题**　如何同时利用内在预测确定程度和材料带来的改变，避免固定规则在轻微冲突时过度干预？
- **方法**　在词元级组合分布差异、熵差和有上下文预测的集中程度，动态调节参数记忆与上下文贡献。
- **核心发现**　原文在所测问答、摘要和长问答中对多个解码基线报告改善，包含低冲突设置。
- **局限**　分布信号依赖被访问模型和推理条件。正确材料、误导材料及开放资料的真实性应单独评价。
- **与报告的关联**　RQ3。用于比较 AdaCAD 与 CoCoA 的信息需求，并支持共同报告低冲突和强冲突条件。 [原文及定位 · Method，Experiments](https://aclanthology.org/2025.emnlp-main.348/)

### 26　上下文与参数记忆并用 · Yufei Tao 等（2024，EMNLP（CCF B））

*When Context Leads but Parametric Memory Follows in Large Language Models*

- **研究问题**　在材料与所知事实相容时，开放式回答会怎样混合两种信息来源？
- **方法**　构建 WikiAtomic，在九个模型上改变可供使用的材料量并分析陈述来源和错误。
- **核心发现**　测量结果显示，给定上下文与参数知识都参与回答，增加同一任务相关材料时幻觉情况会变化。
- **局限**　属于知识一致场景。模型声称的来源及可归因陈述对所用标注敏感，无法确定每项内部因果贡献。
- **与报告的关联**　RQ2，RQ4。提供‘材料正确时已有知识也可能参与’的对照。可与真实冲突实验对看。 [原文及定位 · WikiAtomic，Experimental Results](https://aclanthology.org/2024.emnlp-main.234/)

### 27　ContextConflict 材料内冲突 · Xinye Yang 等（2026，EMNLP（CCF B））

*Large Language Models in Resolving Contextual Knowledge Conflicts*

- **研究问题**　面对多段材料内部的事实、推理、时间等冲突，模型能否给出兼顾证据的回答？
- **方法**　提出六类上下文冲突，构建含 5,781 个样例的推理及摘要基准。另分析模型表示，并用模型激活干预证据利用。
- **核心发现**　受测模型处理复杂冲突仍有困难，并表现出偏向较早证据的倾向。原文干预对所测两类任务有帮助。
- **局限**　数据集以构造冲突和指定任务为主，模型偏好与表示上的测量还需在开放域真实材料中验证。
- **与报告的关联**　RQ1，RQ2，RQ4。补足参数—上下文冲突外的材料—材料冲突。支持平衡材料顺序与保留冲突标签。 [原文及定位 · §§2–5，Tables 1–4，Limitations](https://aclanthology.org/2026.emnlp-main.918/)

### 28　SciFactCheck 专业微调与事实性 · Raia Abu Ahmad 等（2026，EMNLP（CCF B））

*Does Finetuning with Scientific Data Increase Hallucinations? A Multi-domain Factuality Evaluation of LLMs*

- **研究问题**　科学专业数据微调是否一定使语言模型的事实表现更可靠？
- **方法**　构建五个领域的 2,500 个提示，在所选 18 个模型中做基础模型与专业微调模型的最小配对。按无法核实、过度声称和错误归因等错误评价。
- **核心发现**　所选专业微调模型在原文多个科学领域的总体事实可靠性下降，有时用语更肯定。自动评价与专家判断的一致性有限。
- **局限**　现成配对模型有不同训练配方和数据，不能将所有差异归结为单一训练变量。科学陈述的分解和判断还有人工分歧。
- **与报告的关联**　RQ2，RQ3，RQ4。与 Gekhman 的受控微调互证，区分有限场景的表现和通用训练因果结论。用于训练后评估设计。 [原文及定位 · §§2–5，Tables 2–3，Limitations](https://aclanthology.org/2026.emnlp-main.610/)

## 六、期中证据的延续与更新（14 篇）

### 29　大语言模型幻觉综述 · Lei Huang 等（2025，ACM TOIS（CCF A））

*A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions*

- **研究问题**　如何界定 LLM 幻觉，怎样理解机制、检测、缓解和评价？
- **方法**　以事实性和忠实性划分输出错误，再按数据、训练和推理过程组织成因与技术。
- **核心发现**　世界事实和任务给定材料分别构成参照，检索场景需要进一步讨论内部与外部知识冲突。
- **局限**　综述的分类需通过具体标签口径落到应用。不同实验任务的数值不宜横排。
- **与报告的关联**　RQ1，RQ3，RQ4。保留双参照分类的理论起点，与 HalluLens 的定义分歧对读。 [原文及定位 · §§2.3–5，ACM TOIS 正式版](https://doi.org/10.1145/3703155)

### 30　HalluLens · Yejin Bang 等（2025，ACL（CCF A））

*HalluLens: LLM Hallucination Benchmark*

- **研究问题**　怎样区别相对于模型可接触来源的幻觉和相对于现实证据的事实不准？
- **方法**　以训练和推理材料作为来源区分外在与内在幻觉。设计精确短答、维基长答和虚构实体拒答等动态测试。
- **核心发现**　模型写出与过时训练材料一致的内容，仍可能在现实事实标准下答错。误拒答和接受不可答问题应分别看。
- **局限**　封闭模型的真实训练暴露不可直接核实。维基来源和动态生成都是基准的代理设计。
- **与报告的关联**　RQ1，RQ4。明确论文间定义差异，给短问答的可答性和误拒答提供评价变量。 [原文及定位 · §§2–3，Fig. 2，Table 2](https://aclanthology.org/2025.acl-long.1176/)

### 31　HALoGEN · Abhilasha Ravichander 等（2025，ACL（CCF A））

*HALoGEN: Fantastic LLM Hallucinations and Where to Find Them*

- **研究问题**　能否在多任务中自动核查模型生成，并找出训练语料中的可能来源？
- **方法**　为九类任务构造 10,923 条提示，拆出可验证事实并用任务特定评估器标记，针对部分错误查语料。
- **核心发现**　所查语料里可见正确事实、错误事实或脱离语境的表述多种情形。不同任务的错误来源分布不同。
- **局限**　封闭模型用代理语料。语料中的存在或缺失是覆盖线索，需要独立提问或干预才能支持具体知识状态。
- **与报告的关联**　RQ1，RQ2。支撑 K2 的独立溯源与候选归因，也提示粒度和任务设计影响幻觉率。 [原文及定位 · §§3–5，Table 4，Fig. 4a，Limitations](https://aclanthology.org/2025.acl-long.71/)

### 32　准确率评分对猜测的激励 · Adam Tauman Kalai 等（2026，Nature）

*Evaluating large language models for accuracy incentivizes hallucinations*

- **研究问题**　统计学习的约束和准确率式评价为什么可能促使模型猜测？
- **方法**　在明确的数据生成假设下给出错误分析，再改变答对、答错和弃答的收益，比较模型作答与得分。
- **核心发现**　答错和弃答同分会奖励有机会猜对的作答。明确披露评分规则和错误代价可以改变模型选择。
- **局限**　理论下界依赖概率和样本出现条件。评价奖励只是影响猜测的一类因素，代价取决于任务。
- **与报告的关联**　RQ2，RQ4。为正文短答的三类结果及效用推导提供动机，保持决策层与 K1–K3 分开。 [原文及定位 · Fig. 1，Evaluation metrics，Table 1，Methods](https://doi.org/10.1038/s41586-026-10549-w)

### 33　语义熵 · Sebastian Farquhar 等（2024，Nature）

*Detecting hallucinations in large language models using semantic entropy*

- **研究问题**　按含义观察多次回答的变化，能否检测模型不稳定的编造？
- **方法**　多次生成后用双向蕴涵判组，估计语义类的分布和熵。部分设置使用基于频数的离散近似。
- **核心发现**　30 个模型—任务组合中，语义熵的平均 AUROC 为 0.790，词元序列熵为 0.691。重复同一错误时语义熵可能仍低。
- **局限**　开销和语义判组受采样、生成模型与蕴涵模型影响。风险排序本身不裁决陈述事实。
- **与报告的关联**　RQ3，RQ4。作为输出级检测的定量对照，与第三方外部核验和 HALT 的序列信号比较。 [原文及定位 · Fig. 1–2，Results，Methods](https://doi.org/10.1038/s41586-024-07421-0)

### 34　Self-RAG · Akari Asai 等（2024，ICLR（CCF A））

*Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection*

- **研究问题**　生成模型能否学习何时查资料，并判断资料对已生成内容的支持？
- **方法**　在训练中加入检索、相关性、支持度和效用等反思标记，推理时按需检索、生成并选择候选。
- **核心发现**　论文在短答、人物传记和引用任务中展示按需检索和反思的收益，整体效果依赖训练和搜索流程。
- **局限**　与其他模型的总体对比同时改变基座、训练和检索。单独估计检索机制应使用匹配设置。
- **与报告的关联**　RQ3。用于说明检索行动如何和训练及评估结合，与策略路由、对检索材料的忠实性诊断区分。 [原文及定位 · §3，§5.1，Tables 2–3](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html)

### 35　DoLa · Yung-Sung Chuang 等（2024，ICLR（CCF A））

*DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models*

- **研究问题**　调整模型层贡献能否让解码更好地利用已有事实知识？
- **方法**　比较较晚层与选定早层的词汇预测分布，动态选择差异较大的早层，调整下一个词元的分布。
- **核心发现**　在所测 LLaMA 配置的 TruthfulQA、FACTOR 等任务观察到改善。不同测试的最合适早层范围不同。
- **局限**　依赖层级访问和解码控制，无法凭这项改变给模型增加新证据。对新模型需要重新选层和验证。
- **与报告的关联**　RQ3。说明检测内部信息和利用内部信息干预生成是不同用途。对照有无上下文的解码方法。 [原文及定位 · §§2–3，Fig. 1，Table 1](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html)

### 36　R-Tuning · Hanning Zhang 等（2024，NAACL（CCF B））

*R-Tuning: Instructing Large Language Models to Say ‘I Don’t Know’*

- **研究问题**　能否训练模型答可答的问题，并对不确定问题表达不确定或弃答？
- **方法**　采样或比较原模型回答与参考答案，估计模型对问题的可用知识。为不同类别构造包含确定性表述的微调样本。
- **核心发现**　原论文报告选择性作答和已作答正确率改善。精确率、召回和覆盖共同决定是否有利。
- **局限**　可答性标签取决于估计方法。选择性作答分数可能受拒答比例影响，需同时看错误和误拒答。
- **与报告的关联**　RQ3，RQ4。为训练选择性回答提供代表方法，结合 RiskEval 分析表现改进来自分数还是作答政策。 [原文及定位 · §§3–5，Fig. 3，Limitations](https://aclanthology.org/2024.naacl-long.394/)

### 37　LongFact 与 SAFE · Jerry Wei 等（2024，NeurIPS（CCF A））

*Long-form factuality in large language models*

- **研究问题**　怎样在开放式长回答中核查每条事实，并兼顾答案包含的信息量？
- **方法**　LongFact 提供不同主题的长回答问题。SAFE 拆分事实、迭代搜索并独立判断支持，原文提出结合目标事实数的 F1@K。
- **核心发现**　能以原子事实作为测量单位。分析支持比例和可提供事实数可以暴露只写极少内容造成的评分偏差。
- **局限**　核验会受搜索范围、分解与评估模型影响。K 是目标数量的近似，并非各任务的完整事实集合。
- **与报告的关联**　RQ3，RQ4。连接稳定事实的外部核验与长文本覆盖指标。区分提示集和评价工具。 [原文及定位 · §§2–5，SAFE 与 F1@K 定义](https://proceedings.neurips.cc/paper_files/paper/2024/hash/937ae0e83eb08d2cb8627fe1def8c751-Abstract-Conference.html)

### 38　Hallucination Snowballing · Muru Zhang 等（2024，ICML（CCF A））

*How Language Model Hallucinations Can Snowball*

- **研究问题**　模型先作出错误选择后，是否会为解释该选择继续产生自己能识别的错误事实？
- **方法**　构造易错任务并提取错误解释的陈述，脱离错误续写上下文，逐项重新询问同一模型。
- **核心发现**　对所考察的陈述，GPT-4 在独立检查时能够识别出作者所报的 87% 错误。这个数值限定于选出后被核查的陈述。
- **局限**　题型、先答后释的流程和提取陈述的条件决定评价总体，重新识别一项内容也不等于所有错误均能修正。
- **与报告的关联**　RQ2，RQ3。为 K3 提供‘换到独立提问仍可用正确知识’的证据。提醒区分独立检查和已有草稿条件下的推理。 [原文及定位 · §§3–4，Main Results](https://proceedings.mlr.press/v235/zhang24ay.html)

### 39　RAGTruth · Cheng Niu 等（2024，ACL（CCF A））

*RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models*

- **研究问题**　怎样在 RAG 回答中标记没有材料支持或与材料矛盾的部分，并检查检测能力？
- **方法**　在多种任务上构造近 18,000 份 RAG 输出，做实例级和词级人工标注并比较检测设置。
- **核心发现**　给定检索材料后仍可出现无支持或相矛盾的片段，粒度较细的标注有利于定位。
- **局限**　评价对象与给定材料紧密相关。判断一项陈述在现实世界中是否正确，仍需独立参照。
- **与报告的关联**　RQ1，RQ3，RQ4。用作忠实性和句/片段检测的数据例子，与 ConfRAG 的来源分组、SAFE 的独立事实核查比较。 [原文及定位 · §§2–4，Annotation Guidelines](https://aclanthology.org/2024.acl-long.585/)

### 40　ReDeEP · Zhongxiang Sun 等（2025，ICLR（CCF A））

*ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability*

- **研究问题**　能否依据模型内部对外部材料和参数知识的利用程度，识别 RAG 中的错误？
- **方法**　分析内部参数知识提取和上下文复制等信号，用于检测输出是否充分使用检索内容，并做针对内部机制的对照。
- **核心发现**　原文所测设置下组合内部信号有帮助，提示模型如何使用资料比仅判断是否提供资料更有信息量。
- **局限**　要求访问模型内部。训练或验证使用的幻觉标签偏向给定检索材料场景，跨体系迁移需再测。
- **与报告的关联**　RQ3。作为白盒 RAG 检测代表。明确输出是风险及材料使用证据，参数层的因果归因需要额外控制。 [原文及定位 · §§3–4，RAG detection 与 mechanistic analysis](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7daf60e805e596c3bd1e843e72ea5560-Abstract-Conference.html)

### 41　时间问答的弃答训练 · Xinyu Zhou 等（2026，ICLR（CCF A））

*When Silence Is Golden: Can LLMs Learn to Abstain in Temporal QA and Beyond?*

- **研究问题**　模型能否在时间证据相冲突或题目不可答时形成可训练的弃答行为？
- **方法**　在时间相关问答中对比推理监督训练与包含弃答奖励的强化学习，并检查部分非时间任务及不可答样本。
- **核心发现**　带奖励的设置在部分时间问答与不可答识别上有改进，但模型仍可能过度自信。
- **局限**　效果依赖任务构造、基础模型和奖励。不应以单个拒答率判断成功，需结合可答题表现和错误成本。
- **与报告的关联**　RQ3，RQ4。与 R-Tuning 和 RiskEval 对照，从指令微调、奖励和实际决策三个角度研究覆盖与错误。 [原文及定位 · Experiments，Temporal QA，Abstention-aware rewards](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7718914dfe7d5a657bf6261b5f431021-Abstract-Conference.html)

### 42　MINTQA · Jie He 等（2026，ACL（CCF A））

*MINTQA: A Multi-Hop Question Answering Benchmark for Evaluating LLMs on New and Long-tail Knowledge*

- **研究问题**　模型对新出现和长尾事实的多跳回答困难来自哪里，检索在何处有帮助？
- **方法**　按知识新旧和流行度构造多跳问答及子问题，比较闭卷与不同检索策略，并观察逐步推理。
- **核心发现**　论文在 22 个模型中观察到事实长尾、知识更新和检索策略下的不同难点。检索成功仍需后续利用证据。
- **局限**　流行度和时间是代理变量。推理分解、证据检索和使用都可能形成错误，难用总准确率直接定位 K1。
- **与报告的关联**　RQ2，RQ4。为期末知识可用性分析提供分层方式，支持在检索评价中同时记录子问题与最终回答。 [原文及定位 · §§3–4，New/Long-tail knowledge，Sub-question evaluation](https://aclanthology.org/2026.acl-long.18/)

