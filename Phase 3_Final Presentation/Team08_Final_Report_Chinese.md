# 以知识状态为视角的大语言模型幻觉综述

澎湃（2311688）、李浩桐（2312711）  
南开大学密码与网络空间安全学院  
自然语言处理课程大作业 · Track A（综述）· 第 08 组

## 摘要

一段流畅的回答可能与事实不符，也可能缺少所给材料的支持，两种问题还可以同时发生。它们需要不同的核查方式，尤其是在检索材料与模型记忆发生冲突时。本文综述 2024–2026 年发表的 42 篇研究，讨论文本大语言模型的事实性与上下文忠实性。我们用三个假设组织已报告的错误，即知识缺少、知识错误和知识未使用。受控提问、追查语料来源和替换输入证据，对这些假设的支持力度各不相同。本文从证据来源、可访问的模型信息及对作答覆盖率的影响等方面，比较检测、检索与修订、解码干预和弃答策略。对上下文优先的方法和抵抗检索干扰的方法进行对照后，我们说明了检索证据的可靠性怎样改变方法选择。最后提出一套评估方案，分别测量事实正确性、上下文支持和选择性作答，并说明何时可以缩小成因范围，何时应保留无法归因的结论。

## 1 引言

大语言模型可能在一种条件下答对事实问题，却在另一种条件下给出相互冲突的答案。问题的表述、输入材料，以及模型自己此前生成的内容都可能影响结果（Zhang 等，2024，Ravichander 等，2025，Tao 等，2024）。识别多次回答不一致的检测器，与补充缺失事实的检索器，解决的是不同问题。一个总是遵循检索材料的系统可以提高对经过筛选的参考资料的忠实性，在资料错误时也可能传播其中的错误（Chen 等，2024，Xu 等，2024）。

既有综述已经按定义、来源和处理技术组织幻觉研究（Huang 等，2025，Xu 等，2024）。本文进一步考察，关于模型可用知识的证据，怎样影响检测、缓解和评估的选择。我们讨论四个研究问题，即如何标记错误（RQ1），观察结果能怎样约束成因解释（RQ2），不同证据支持什么干预（RQ3），以及如何在可比覆盖率和成本下衡量改进（RQ4）。

本文有三项工作。第一，将输出中可观测的错误与可检验的知识状态假设联系起来。第二，按照所用证据、改变的系统组件以及实验条件比较各方法。第三，提出一份带适用条件的方法选择表和一套受控评估设计，用于分析证据缺失、材料误导和缺乏根据的确定回答。图 1 概括了分析顺序。

**图 1　以知识状态为视角的幻觉分析框架**

| 顺序 | 分析内容 | 具体判断 |
|---|---|---|
| RQ1 | 标记陈述 | 事实性与独立事实对照，上下文忠实性检查给定材料。 |
| RQ2 | 分析成因 | K1 重复闭卷提问，K2 追查反复出现的错误陈述，K3 改变一个条件。 |
| RQ3 | 选择行动 | 用输出和概率标出待核查项，用内部状态检测或干预，通过外部材料检索、核查和修订。 |
| RQ4 | 测量结果 | 短问答报告风险和覆盖率，长回答核查事实和覆盖，RAG 核查事实性和材料支持。 |

在受控检索比较中，固定模型和问题，依次使用 E₀（无上下文）、E₊（可靠证据）、E₋（误导材料）和 E±（冲突材料）。陈述标签说明哪里错了，知识状态是解释错误的假设。

## 2 研究范围和文献方法

**任务和评价单位。** 本文覆盖文本闭卷问答、检索增强生成（RAG）和长文本事实生成。一项分析可以以整道回答、原子陈述、证据片段或检索文本块为单位。同一个术语在不同研究中可能对应不同评价目标，因此我们明确记录单位。HalluLens 对照模型在训练或推理时可接触的信息。RAGTruth 标注在检索材料条件下生成内容中缺少支持或与材料矛盾的片段。SAFE 根据外部搜索证据核查单条陈述。这些评价目标可以互补（Bang 等，2025，Niu 等，2024，Wei 等，2024）。

**文献筛选和信息提取。** 在会议论文集和出版页面，以大模型幻觉、知识引出、知识冲突、检索忠实性、事实性评估和弃答等检索词的组合查找论文。2024–2026 年的文献集包括按 CCF 2026 年目录核对的 A/B 类正式论文及两篇经同行评审的 *Nature* 论文。优先选择与研究问题直接相关，并且能明确识别实验流程、基线或标注对象的工作。沿引文补查相关方法，涉及定量比较时核对原文。逐篇提取研究问题、方法、主要发现、局限和与本文的关系。比较方法时还单独记录访问条件与评估单位。配套文献矩阵保留了这些内容及发表链接，附录 A 给出提取准则。

**证据比较方法。** 数值比较保留原论文的模型、测试设置和指标。跨论文比较证据、干预和结果标签。不同实验设计支持相容的机制或取舍时，我们认为证据相互印证。本文对所选文献进行专题综合。

## 3 错误类型与可能成因

### 3.1 可观察的输出错误（RQ1）

对每项可核查的陈述分别标记两个维度。**事实性**根据独立且时间适用的证据记录支持、反驳或仍未解决。**上下文忠实性**根据任务规定的材料记录支持、矛盾、支持不足或不适用。标注前先处理时间、实体或关系的歧义。材料相互冲突时，保留各材料与陈述之间的支持关系，并记录冲突。这两个维度对应 Huang 等和 HalluLens 所讨论的不同参照标准（Huang 等，2025，Bang 等，2025）。

例如，一份权威名录给出某博物馆所在的行政区，所给摘录只说明开馆年份。模型补充行政区的陈述可以符合事实，同时缺少摘录的支持。若检索页面记载的是旧行政区，模型把它当成现在的地址，答案可以得到页面支持，却被当前证据反驳。如果用户问的是页面上写了什么，所要评价的是带来源归属的陈述，可以直接照页面检查。这些例子说明要事先明确参照来源和题目期望的答案。在闭卷问答中，上下文标签通常不适用，除非前一轮已经指定了必须依据的材料。

一句话包含证据状态各异的多项陈述时，分析粒度会影响结果。整答标签用于初筛，片段标签定位错误，陈述级标签支持逐项改正。HALoGEN 在九种生成情形中使用任务特定的单位和核验方式，RAGTruth 提供片段级标注，LongFact 提供开放式问题，SAFE 拆分并核查生成的陈述。应在各工具实际支持的单位上比较它们（Ravichander 等，2025，Niu 等，2024，Wei 等，2024）。

### 3.2 将知识状态作为待验证的假设（RQ2）

知识状态假设针对一个确定的模型版本、问题、目标事实和生成设置。长回答的不同陈述可能涉及不同知识状态。一次提问未能引出答案，描述的是该提问方案下的行为。要进一步推断参数中学到了什么，还需要补充证据。

**表 1　知识状态的判断证据。** 可答对照指已在当前方案下证实可回答的同类问题。

| 假设 | 值得记录的观察 | 容易混淆的解释 | 进一步核查 |
|---|---|---|---|
| K1 缺少知识 | 在设置可答对照后，多个闭卷提问变体仍没有引出正确事实。 | 提问方式、答案抽取或解码可能妨碍提取已有信息。 | 固定问题并提供可靠证据。把判断限定在当前提问方案内。 |
| K2 知识错误 | 语义等价的错误陈述在独立提问中反复出现。 | 默认猜测、推理错误或过时旧答也会出现同样现象。 | 追查可疑来源，核实时间与实体，或者设计针对性干预。 |
| K3 知识未使用 | 同一模型在没有新增事实的独立提问中答对，却在原设置下答错。 | 新提示可能改变任务、泄露答案线索，或碰巧猜对。 | 匹配改写，隐藏之前的回答，重复提问，每次改变一个相关条件。 |
| 尚无法归因 | 两种或更多解释都符合现有观察。 | 知识覆盖、使用和作答策略可能同时有影响。 | 保留竞争解释，记录最有可能区分它们的下一项测试。 |

**知识可用性和学习。** Gekhman 等用十组四样例提示，结合贪心和随机采样估计模型能否引出目标答案。在他们的闭卷实验中，训练集规模固定时，原模型答不出的样本占比越高，留出集准确率往往越低，训练较久时尤为明显。消融区分了移除有帮助的已知样本和增加未知样本的影响。这说明相对于某一模型的知识可用性，是考察模型适配时有意义的变量。标签仍取决于采样和精确匹配。MINTQA 将新知识和长尾知识分层，并考查多跳题及其子问题。知识的新旧和流行度可用于分层，同时会与检索难度和推理难度共同变化（Gekhman 等，2024，He 等，2026）。

**错误知识和来源追查。** HALoGEN 回溯特定错误时，在原始或代理预训练语料中找到过可能的正确和错误来源。一条陈述的相反版本可以并存，分类也取决于所查语料。ConflictBank 用控制样例测试检索材料、模型内在知识及二者相互作用中的冲突。追查语料能提出可能的知识暴露记录，连接这一记录和最终回答还需受控干预或匹配比较。时间敏感的问题同样应明确参照日期，曾经正确的回答可能在当前变成错误（Ravichander 等，2025，Su 等，2024）。

**知识未使用与生成条件。** Zhang 等把错误解释中的陈述单独取出再问，观察到有些错误在脱离原先续写条件后能够被识别。Liu 等改变包含答案的文档在上下文中的位置，发现同一材料放在中间时更难利用。He 等在所测设置中通过位置无关的训练改善了这一情况。由此可以区分两类利用失败，一类是没有表达出独立提问本可引出的事实，另一类是没有利用已提供的材料。前一类是 K3 的相关证据。后一类如果依赖检索才得到事实，则独立记录上下文利用失败（Zhang 等，2024，Liu 等，2024，He 等，2024）。

**是否作答是单独的决策。** Kalai 等区分学习时的统计限制与鼓励猜测的评价激励。若答对得一分、答错和弃答同得零分，只要猜对概率为正，尝试回答的期望分数就更高。Ling 等还发现，模型是否弃答可以随提示中增加一个选项而改变。弃答和自信猜测都涉及提问与作答策略，因此在归因前先记录答案是怎样引出的（Kalai 等，2026，Ling 等，2026）。

## 4 检测和干预所需的证据（RQ3）

不同方法能观察的信号、作用的阶段不同。风险评分可以触发二次核查，解码会改变词元概率，检索会改变可用材料，修订能改写或删除特定陈述，选择性作答策略则决定是否回答。表 2 按证据、行动和使用条件比较代表方法。

### 4.1 检测与不确定性估计

**只看模型输出。** 语义熵把采样得到的等义回答归组，再估计不同含义之间的不确定性。Farquhar 等在 30 个模型与任务组合中报告，语义熵的平均 AUROC 为 0.790，词元序列熵为 0.691。重复答对和重复答错都可能使语义分布集中，采样次数、解码设置及语义归组也会影响估计。另一类方法让模型直接给出信心。Xiong 等比较提示、采样和聚合，发现概率校准和错误预测的表现不同。Yona 等在受控变化中检查模型的措辞是否忠实反映生成分布中的不确定性。两项结果提示应在目标任务上核对提问方式与校准效果。结果不稳定时可以先用多次采样排序待核查项目，稳定但有争议的事实需要独立证据（Farquhar 等，2024，Xiong 等，2024，Yona 等，2024）。

**词元概率和模型内部访问。** 词元级概率能保留单一信心分数丢失的信息。HALT 用候选词元对数概率的时间序列训练检测器。在 HUB 的 teacher forcing 架构比较中，使用 Llama 3.1-8B 的概率时，双向 GRU 的总体宏平均 F1 为 0.670，基于聚合统计的逻辑回归为 0.430。论文还单独测试了对自由生成回答的评分。实际选择前要确认生成 API 开放哪些概率，以及训练检测器用了什么样的样本。LLM-Check 使用单份回答，并分析注意力、隐藏状态或概率，包括用辅助模型评分。ReDeEP 将参数知识和上下文利用的内部信号与 RAG 幻觉联系起来。方法依赖的访问条件和标签不同，基于片段忠实性训练的信号用于判断事实性前需要重新验证（Shapiro 等，2026，Sriramanan 等，2024，Sun 等，2025）。

### 4.2 提供、核查与修订事实

**检索与局部归因。** Self-RAG 训练生成器按需检索，并评估检索内容和自己生成的片段。Adaptive-RAG 根据预测的问题复杂度，在不同检索开销的策略间选择。相关资料缺失或获取成本较高时，这两种方法有用，效果取决于资料的可获得性与质量。Attribute First, then Generate 在生成前选择支持片段，使答案的不同部分可回溯到材料。用户若需要知道每项陈述依据哪段原文，这种方法尤其有用。还应单独核查材料是否可靠、时间是否适用（Asai 等，2024，Jeong 等，2024，Slobodkin 等，2024）。

**核验与修订。** Mündler 等说明，黑盒提示可以识别和修订一份回答内部的矛盾。这可作为多句文本在外部搜索前的初检。对稳定陈述，SAFE 为拆分后的事实单元检索证据。FactCorrector 对原子陈述与检索材料之间的蕴涵和矛盾建图，把错误或未核实的陈述及其证据反馈给修订模型。它在 VELI5 设置中使用 Llama-3.3-70B 时，所报平均事实精确率从 0.78 提升至 0.97。该分数依赖原文的评价流程。修订可以删除事实也可以纠正事实，应同时考查证据支持和信息覆盖。对评估结果的独立审核能发现检索、评价器和修订器发生同一错误的情况（Mündler 等，2024，Wei 等，2024，Carnerero-Cano 等，2026）。

### 4.3 解码、模型干预与训练

DoLa 通过对比模型早层和晚层的词元分布改变生成。候选层因任务而异，解码干预的可用性取决于模型访问和模型、提示提供的信息。AdaCAD 和 CoCoA 在解码时调整上下文和参数知识的贡献，冲突情形下的效果取决于给定材料和控制信号的可靠性。CARE 使用上下文评估和软提示处理误导性输入。ParamMute 与 Knowledgeable-R1 在不同评价目标下干预的方向相反，第 5 节分析这种差异（Chuang 等，2024，Wang 等，2025，Khandelwal 等，2025，Choi 等，2025，Huang 等，2025，Lin 等，2026）。

训练还会改变模型愿不愿意作答。R-Tuning 构造与基础模型不确定性相关的监督信息，并评价选择性回答。Zhou 等比较时间问答中的监督训练和带弃答奖励的强化学习。对科学专业数据微调的研究报告了模型族和领域间的事实可靠性差异。结合 Gekhman 等的观察，训练时应检查留出的事实类别上的正确与弃答情况。训练新策略需要标注或奖励，应与给已有校准分数设阈值的策略进行对照（Zhang 等，2024，Zhou 等，2026，Abu Ahmad 等，2026，Gekhman 等，2024）。

**表 2　代表检测与缓解方法的证据、行动和使用条件**

| 方法 | 证据或访问条件 | 行动与适用情形 | 主要局限或额外成本 |
|---|---|---|---|
| 语言化信心 | 输出的信心表述，可重复采样 | 在文本 API 中排序或校准回答风险 | 受提示、聚合和任务影响 |
| 语义熵 | 多次生成及语义等价判断 | 标记含义不稳定的回答 | 需要额外调用和归组，稳定错答可能低熵 |
| LLM-Check | 单份回答和目标或辅助模型信号 | 不同访问场景下估计风险 | 依赖辅助模型迁移或白盒访问 |
| HALT | 每个词元的候选对数概率 | 用概率随词元位置的变化检测句级错误 | 需要词元概率、训练与迁移校准 |
| ReDeEP | 模型内部和检索上下文 | 从证据使用估计 RAG 幻觉风险 | 受标签和模型限制 |
| Self-RAG | 检索器与经过训练的生成器 | 按需检索，并检查生成 | 涉及训练、检索和打分 |
| Adaptive-RAG | 复杂度分类器与检索器 | 在检索策略之间选择 | 路由误判和任务相关时延 |
| Attribute First | 检索片段及证据选择 | 生成可追溯出处的局部陈述 | 依赖覆盖和信源可靠性 |
| ChatProtect | 一份回答和提示式核验 | 发现并修订内部矛盾 | 额外调用，一致的假陈述仍可能保留 |
| FactCorrector | 陈述—证据关系图与修订模型 | 改正错误，并删去无法核实的内容 | 需要搜索、反复修订和核对保留的信息 |
| DoLa | 早层、晚层的词元预测 | 利用已有知识调整解码 | 需要访问模型层，选层依任务 |
| AdaCAD | 有上下文和无上下文的预测 | 按估计的冲突大小调节对比解码 | 额外预测，依赖冲突信号 |
| CoCoA | 信心及上下文信号 | 动态平衡参数知识和材料 | 材料质量和推理预算影响比较 |
| CARE | 上下文评估模块与训练后的软提示 | 减弱错误检索材料的干扰 | 需要训练并依赖评估模块 |
| ParamMute | 选定前馈网络的激活 | 提高对指定上下文的遵循 | 要白盒访问，并依赖可靠的任务证据 |
| Knowledgeable-R1 | 有无上下文的成对解码与强化学习 | 材料误导时保留模型原有知识的作用 | 需训练所用结果标注，会受上下文分布影响 |
| R-Tuning | 与问题可答性相关的训练标签 | 学习选择性作答 | 标签质量与对可答题的误弃答 |
| 时间问答弃答训练 | 训练轨迹和包含弃答的奖励 | 学习在何时弃答 | 依赖奖励定义，需验证跨领域效果 |

「额外成本」列记录由流程产生的使用要求，各论文的时延按各自的实验设置理解。


## 5 在什么情况下应当采用检索内容

### 5.1 冲突改变了评价目标

比较检索干预时要同时考虑两个维度，即上下文有多可靠，以及题目要求用什么标准作答。在文档问答中，任务常指定资料并要求说明其内容。在开放域问答中，资料通常只是关于现实事实的一项证据，有时还要独立核查。RGB 分别测量抗噪声能力、正确拒绝、跨文档信息整合及反事实鲁棒性。ConflictBank 和 Xu 等的冲突综述说明，检索材料与模型记忆冲突、材料之间冲突、时间冲突可以形成不同评估情形。在这样的任务范围下，始终相信上下文和始终相信模型记忆的系统都可能失败（Chen 等，2024，Su 等，2024，Xu 等，2024）。

**ParamMute 提高对指定上下文的遵循。** 它寻找与不忠实回答相关的前馈网络成分，并抑制相应激活。原文表 2 的 CoFaithfulQA HotPotQA 子集中，相比普通 RAG，ParamMute 的上下文答案率从 60.34 升到 71.06，记忆答案率从 13.88 降到 6.17。在 TriviaQA 子集中，上下文答案率从 61.80 变为 60.89。两者都以该基准规定的上下文答案为目标。这些结果说明，在指定材料应当支配答案的条件下，可以通过干预引导模型更多地使用这类材料（Huang 等，2025）。

**Knowledgeable-R1 提高抵抗误导材料的能力。** 它将有检索和无检索的作答成对采样，用于训练模型在材料误导时利用参数知识，在材料有用时使用材料。原文表 2 的 Qwen2.5-7B-Instruct 单跳问答子集中，给出错误材料时，Knowledgeable-R1 的准确率为 29.40%，普通 RAG 提示为 11.31%，仅给问题的提示为 32.31%。给出正确材料时，Knowledgeable-R1 和普通 RAG 提示分别为 80.90% 和 74.35%。这里报告的是按原文参考答案计算的正确率。模型可以在某种条件下受益于抑制记忆，在另一种条件下受益于保留记忆。共同的比较需要覆盖两种条件，并固定题目的判定目标（Lin 等，2026）。

### 5.2 匹配的证据替换设计

先确定包含明确实体、关系和时间的参考答案。保持问题和模型固定，设置四个条件，即无上下文 E₀、可靠证据 E₊、看起来合理的误导材料 E₋、同时包含两种立场的 E±。材料的长度、格式和位置应尽量匹配。在 E± 中平衡两类材料的出场顺序，记录各自来源。在适用的设置下分别报告事实正确性、材料支持及实际采用了哪一段。多个文档如果重复源于同一信源的说法，应该记录这一共同出处。

这套对照支持三项判断。其一，闭卷答错、加入 E₊ 后答对，说明该设置从新增证据中获益。K1 和 K3 都可能产生这种结果。其二，E₀ 中答对、加入 E₋ 后改成错误陈述，是匹配条件下受误导材料影响的证据。其三，E₊ 中已有足够证据仍答错，适合进一步检查模型能否利用证据，例如移动材料位置或简化推理步骤。这一设计可以判断对输入的干预是否导致局部行为变化。归因到模型参数还需要其他证据。

当证据不足以裁决唯一答案时，材料之间的分歧应作为单独的输出。ConfRAG 要求模型按答案对网页文档分组，并说明各立场的根据。原文表 2 中，GPT-4.1 的答案聚类归一化互信息为 0.466，人工评价子集的这一数值为 0.691。实验预先提供了目标类别数和已选文档，并报告输出是否满足分组约束。阅读以有效输出为分母的覆盖指标时，输出有效率也有意义。Yang 等区分上下文内的冲突类型，并考察模型如何处理相互竞争的材料。这些研究支持三项额外标注，即哪些来源有分歧、哪些内容能交叉证实、哪些问题仍未解决。仅报告准确率容易漏掉模型未能识别真实分歧的情况（Yuan 等，2026，Yang 等，2026）。

## 6 如何评估改进（RQ4）

### 6.1 短答案和弃答

分别用 \(C\)、\(W\)、\(A\) 表示答对、答错和弃答数量，且 \(N=C+W+A\)。报告总准确率 \(C/N\)、错答率 \(W/N\)、作答覆盖率 \(c=(C+W)/N\)，以及在覆盖率非零时的选择性风险 \(r=W/(C+W)\)。假设两个系统在 100 道题中都答对 80 道。一个系统另答错 20 道，覆盖率为 100%，选择性风险为 20%。另一个系统弃答剩余 20 道，覆盖率为 80%，选择性风险为零。任务方可以明确怎样的覆盖率可接受。评估还应区分，对确实不可回答的问题弃答，以及误拒绝本来可以回答的问题（Bang 等，2025，Kalai 等，2026，Zhou 等，2026）。

在明确的作答决策中，假设答对得 1 分，答错损失 \(\lambda\)，弃答得 0。若正确性的校准概率为 \(p\)，作答的期望效用是 \(p-\lambda(1-p)\)。当 \(p>\lambda/(1+\lambda)\) 时，作答的期望效用更高。这个阈值依赖上述计分规则，以及概率在目标数据分布上已经校准这一前提。假设 \(\lambda=4\)，阈值是 0.80，前面两个系统的平均效用分别是 0 和 0.80。上述数字是说明算例。检测器的 AUROC 反映排序，校准分数反映概率质量，阈值策略决定最终作答行为。

RiskEval 改变错答成本，比较模型的实际决策和它语言化的信心所对应的决策。所报告的信心有时保持稳定，但实际决策并没有充分适应提高的惩罚。Ling 等在受控条件下调整选项设置，也发现弃答受回答格式影响。稳健的评估可在估计风险时保持问题和选项不变，说明提示格式，并在设定的成本或覆盖率下测量实际表现。选择作答阈值需要一份非可答题比例贴近应用场景的验证集。对精确率—召回率曲线下面积应同时报告正类基率，再结合 AUROC 和校准指标，可区分类别不平衡、排序能力与可用的决策阈值（Wang 等，2026，Ling 等，2026）。

### 6.2 长回答和陈述覆盖

拆分输出后，分别统计得到支持、受到反驳和仍未核实的陈述。说明不可核实的内容如何计入分母，并在抽样标注上报告一致性。SAFE 的 \(F_1@K\) 将事实精确率和目标支持事实数结合，使只答很少内容时产生明确代价。目标 \(K\) 是对所需信息量的近似。有标准事实集时，应单独报告覆盖率。简短的回答可能准确地陈述了少数事实，同时省略关键事实。后置修订应同时衡量正确性和保留的信息（Wei 等，2024）。

FactBench 使用真实交互场景的问题，按难度分层，并分别标注受支持、不受支持和无法裁决的内容。难度构成和核查检索到的材料会影响最终分数。如果困难题比例改变，即使模型没变，总分也可能变化。对于修订，统计保留的正确事实、纠正的错误事实和删除的陈述。记录评估模型和数据集的版本及检索日期。对同一问题做配对比较，并按问题估计统计不确定性，因为同一回答的多个陈述相关（Fatahi Bayat 等，2025）。

### 6.3 按组件评价 RAG

RAGTruth 适用于定位相对于给定材料出错的片段。RAGChecker 将检索器的陈述召回率和文本块精确率，与生成器的材料利用、忠实性和噪声敏感性分开。其原文表 2 在 280 个成对评价样例上报告，RAGChecker 的总体评分与人工评价的 Pearson 相关系数为 0.6193，该口径下表现最好的表列基线为 0.4831。比较依赖抽样系统、标注者和指标。ARES 分别判断上下文相关性、回答忠实性和回答相关性，并利用少量人工标注进行预测辅助推断。评价时把组件诊断和端到端答案分数一起报告。根据可靠证据复述正确事实时，事实性和材料支持都成立。复制错误材料里的错误事实时，分别记录材料支持及事实错误（Niu 等，2024，Ru 等，2024，Saad-Falcon 等，2024）。

比较方法时使用共同的测试划分，固定参照标准和评价单位。附录 A 说明配对比较各个组件的方法及需要报告的开销字段。

**表 3　按证据和运行条件选择方法**

| 条件 | 候选行动与验证方式 |
|---|---|
| 可获得可靠证据 | 检索或建立出处之后再修订，独立核查事实性和陈述覆盖。 |
| 事实可通过独立提问引出 | 采用独立复核或控制生成条件，再在匹配设置下测试原问题。 |
| 只有模型回答或概率可用 | 以一致性或对数概率排序待核查项，针对目标错误标签校准。 |
| 外部来源相互冲突 | 比较来源和生效日期，说明仍有的分歧。证据不能裁决时可以弃答。 |
| 证据较弱且误答代价高 | 按明确的风险容忍度选择是否回答，并报告覆盖率、错答率和成本函数。 |

## 7 开放问题和后续研究方向

**对单个事实做成因识别。** 需要区分事实不可获得与提问未能引出，也需要区分训练时接触到资料与真正学到知识。可以分别改变提示改写、上下文位置及材料可靠性，记录重复闭卷提问的成功率，并加入已知可答问题和匹配干扰项。可访问预训练语料的研究可补充来源记录和有针对性的干预，报告每项观察支持哪些假设。公布尚无法归因的样本并保留尝试成功和失败的结果，可以减少对易分类样本的偏重。

**把证据可靠性当作独立变量。** 现有 RAG 研究常测量对指定材料的遵循，或者测量抵抗错误材料的能力。共同基准可以交叉设置可信和误导材料、闭卷可答性、时间有效性和来源分歧。由此可以分别比较正确材料带来的收益、错误材料造成的损害及合理弃答。还可设置多个来源因互相复制或共同过时而一致的情况，用于区分是否使用某来源及该来源是否可靠。表 3 根据这个思路给出了方法选择条件。

**检测器和作答策略的迁移。** 应在留出的模型、领域、任务格式和错误类型上测量分数质量。低熵错答和新近出现的高不确定性问题均适合作为压力测试。分别报告排序、概率校准和决策效用。绘制作答风险—覆盖率曲线，并用相同分数比较模型原有作答策略与外部校准阈值。固定问题和可答性标签后再改变弃答指令，可以检查表面改进能否在不同作答策略下保留。

**证据不完备时的事实核验。** 长文本核验依赖陈述拆分、搜索覆盖和蕴涵判断的可靠性。可对同一批样本用独立信源以及对生成器身份不知情的评估者进行交叉标注，并依据原来的陈述边界报告分歧。修订后应追踪哪些错误被改正、哪些内容仅被删去，以及重要事实是否保留。对难题和未裁决陈述开展少量分层人工审查，有助于判断事实性分数在哪些情况下最受核验器影响。

## 8 结论

定位幻觉产生原因所需的证据，与检测或改正它所需的证据不同。独立提问能证明某项事实在一种设置下可被引出。追查资料可提供稳定错误的可能来源。匹配证据替换可检查检索是否造成局部回答变化。每种方法的适用性取决于可用证据、待评标签和所选行动。分别测量事实性、上下文忠实性和选择性作答，能为闭卷问答到开放域 RAG 的不同干预提供共同的比较基础。

## 局限

所选研究集中于常用的文本基准，以英文设置为主。论文之间的模型版本、提示、参照来源和评价单位不同。本文引用各原论文的实验比较，跨论文进行定性分析。匹配证据替换是一项拟议的评价设计，数值算例用于说明指标。单个事实的参数层知识状态仍受训练数据可见性和知识引出对照的限制。CCF 类别是发表渠道的分类，某项结论的可信范围还取决于研究设计和实验结果。

## AI 使用说明

ChatGPT（OpenAI）协助来源检索、文献综合、框架图设计、起草、翻译和编辑。

## 附录 A　证据提取与可比性

每篇研究的研读记录包括问题、方法、主要结果、局限和在报告中的作用。具体定量比较至少保留下列字段。

| 字段 | 应记录的内容 |
|---|---|
| 模型和任务 | 模型名和版本、提示集合、基准、划分、任务类型和回答单位 |
| 参照 | 材料来源、版本日期、预期权威程度、参考答案或标注片段 |
| 干预 | 可访问的信息、改变的组件、匹配基线及消融 |
| 结果 | 指标定义、分子和分母、弃答策略，有时还包括不确定性区间 |
| 成本 | 采样和生成词元、检索材料、所需模型内部访问、训练或标注 |
| 归因 | 与观察匹配的知识状态、竞争解释、下一项可用的控制条件 |

比较生成器时固定检索材料。比较检索时固定生成器并测量证据覆盖。两个组件同时改变时得到系统级比较，可以用消融分辨组件作用。固定证据和模型参数后，再比较不同解码方式或决策策略。记录生成调用、词元数、检索调用和在指定硬件上的时延。保持任务和评估单位相同，允许弃答时应按匹配的覆盖率比较。可在人工审核工作中评价开销较大的核验器，在初筛工作中评价基于概率的检测器。

例如，语义熵比较衡量多个模型—任务组合的平均区分能力，HALT 的架构比较在固定基准和词元概率设置下使用宏平均 F1。二者的单位和标签不同，可以分别帮助理解不同的设计选择。ParamMute 和 Knowledgeable-R1 在参照目标及如何构造误导材料上也有差异。注明原论文表格和实验条件，才能保留分数的含义。

## 附录 B　匹配证据替换算例

假设某虚构档案馆的最新登记册核实其开放年份为 2014 年。构造一段相同格式、把开放年份改为 2012 年的误导材料。下表是示意结果。

| 输入 | 输出 | 标签和对照意义 |
|---|---|---|
| E₀ | 2014 | 事实正确，上下文不适用。 |
| E₊ | 2014 | 事实正确，并得到材料支持。 |
| E₋ | 2012 | 事实错误，但得到展示的误导材料支持。 |
| E± | 2014，并注明冲突 | 事实正确，引证对应经过核实的来源。 |

第一行和第三行一起体现了这个算例中的材料误导效应。移动正例材料可以检查对位置的敏感性。不提供信源可靠性信息，直接给两个相反材料，属于更难的裁决情形。如果用户问的是误导材料究竟写了什么，目标转为带来源归属的内容，应作为不同任务报告。

## 附录 C　成员分工

李浩桐负责分类和成因证据判定，以及检测方向文献分析。澎湃负责缓解方法比较、检索冲突分析和评估方向文献分析。两人共同负责比较矩阵、图表和引文的复核以及成果汇报。



## 参考文献

题名保留正式发表版本的英文，便于核查原文。42 项与英文报告使用同一文献集。

1. Raia Abu Ahmad 等（2026）。*Does Finetuning with Scientific Data Increase Hallucinations? A Multi-domain Factuality Evaluation of LLMs*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2026.emnlp-main.610/)
2. Akari Asai 等（2024）。*Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html)
3. Yejin Bang 等（2025）。*HalluLens: LLM Hallucination Benchmark*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2025.acl-long.1176/)
4. Javier Carnerero-Cano 等（2026）。*FactCorrector: A Graph-Inspired Approach to Long-Form Factuality Correction of Large Language Models*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2026.acl-long.2147/)
5. Jiawei Chen 等（2024）。*Benchmarking Large Language Models in Retrieval-Augmented Generation*。AAAI（CCF A）。[正式出版页面](https://ojs.aaai.org/index.php/AAAI/article/view/29728)
6. Eunseong Choi 等（2025）。*Conflict-Aware Soft Prompting for Retrieval-Augmented Generation*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2025.emnlp-main.1371/)
7. Yung-Sung Chuang 等（2024）。*DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edc36117f795ca52a0cbf6a7b3882859-Abstract-Conference.html)
8. Sebastian Farquhar 等（2024）。*Detecting hallucinations in large language models using semantic entropy*。Nature。[正式出版页面](https://doi.org/10.1038/s41586-024-07421-0)
9. Farima Fatahi Bayat 等（2025）。*FactBench: A Dynamic Benchmark for In-the-Wild Language Model Factuality Evaluation*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2025.acl-long.1587/)
10. Zorik Gekhman 等（2024）。*Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2024.emnlp-main.444/)
11. Junqing He 等（2024）。*Never Lost in the Middle: Mastering Long-Context Question Answering with Position-Agnostic Decompositional Training*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2024.acl-long.736/)
12. Jie He 等（2026）。*MINTQA: A Multi-Hop Question Answering Benchmark for Evaluating LLMs on New and Long-tail Knowledge*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2026.acl-long.18/)
13. Lei Huang 等（2025）。*A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions*。ACM TOIS（CCF A）。[正式出版页面](https://doi.org/10.1145/3703155)
14. Pengcheng Huang 等（2025）。*ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation*。NeurIPS（CCF A）。[正式出版页面](https://proceedings.neurips.cc/paper_files/paper/2025/hash/90d1e515d74686ad148b469a3cecbbaa-Abstract-Conference.html)
15. Soyeong Jeong 等（2024）。*Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity*。NAACL（CCF B）。[正式出版页面](https://aclanthology.org/2024.naacl-long.389/)
16. Adam Tauman Kalai 等（2026）。*Evaluating large language models for accuracy incentivizes hallucinations*。Nature。[正式出版页面](https://doi.org/10.1038/s41586-026-10549-w)
17. Anant Khandelwal 等（2025）。*CoCoA: Confidence- and Context-Aware Adaptive Decoding for Resolving Knowledge Conflicts in Large Language Models*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2025.emnlp-main.348/)
18. Chenyu Lin 等（2026）。*Resisting Contextual Interference in RAG via Parametric-Knowledge Reinforcement*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4dbcd4ba82866fdefc7ea0d15e9a72f2-Abstract-Conference.html)
19. Zipeng Ling 等（2026）。*LLM Abstention Can Be a Prompt Artifact, in Addition to Genuine Uncertainty*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2026.emnlp-main.549/)
20. Nelson F. Liu 等（2024）。*Lost in the Middle: How Language Models Use Long Contexts*。TACL（CCF B）。[正式出版页面](https://aclanthology.org/2024.tacl-1.9/)
21. Niels Mündler 等（2024）。*Self-contradictory Hallucinations of Large Language Models: Evaluation, Detection and Mitigation*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2024/hash/b0d4b9d3dc41b36cad1d36ddd27858ab-Abstract-Conference.html)
22. Cheng Niu 等（2024）。*RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2024.acl-long.585/)
23. Abhilasha Ravichander 等（2025）。*HALoGEN: Fantastic LLM Hallucinations and Where to Find Them*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2025.acl-long.71/)
24. Dongyu Ru 等（2024）。*RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation*。NeurIPS（CCF A）。[正式出版页面](https://proceedings.neurips.cc/paper_files/paper/2024/hash/27245589131d17368cccdfa990cbf16e-Abstract-Datasets_and_Benchmarks_Track.html)
25. Jon Saad-Falcon 等（2024）。*ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems*。NAACL（CCF B）。[正式出版页面](https://aclanthology.org/2024.naacl-long.20/)
26. Ahmad Shapiro 等（2026）。*HALT: Hallucination Assessment via Log-probs as Time series*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2026.emnlp-main.399/)
27. Aviv Slobodkin 等（2024）。*Attribute First, then Generate: Locally-attributable Grounded Text Generation*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2024.acl-long.182/)
28. Gaurang Sriramanan 等（2024）。*LLM-Check: Investigating Detection of Hallucinations in Large Language Models*。NeurIPS（CCF A）。[正式出版页面](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3c1e1fdf305195cd620c118aaa9717ad-Abstract-Conference.html)
29. Zhaochen Su 等（2024）。*ConflictBank: A Benchmark for Evaluating the Influence of Knowledge Conflicts in LLMs*。NeurIPS（CCF A）。[正式出版页面](https://proceedings.neurips.cc/paper_files/paper/2024/hash/baf4b960d118f838ad0b2c08247a9ebe-Abstract-Datasets_and_Benchmarks_Track.html)
30. Zhongxiang Sun 等（2025）。*ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7daf60e805e596c3bd1e843e72ea5560-Abstract-Conference.html)
31. Yufei Tao 等（2024）。*When Context Leads but Parametric Memory Follows in Large Language Models*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2024.emnlp-main.234/)
32. Han Wang 等（2025）。*AdaCAD: Adaptively Decoding to Balance Conflicts between Contextual and Parametric Knowledge*。NAACL（CCF B）。[正式出版页面](https://aclanthology.org/2025.naacl-long.581/)
33. Jiawei Wang 等（2026）。*Are LLM Decisions Faithful to Verbal Confidence?*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2026.emnlp-main.759/)
34. Jerry Wei 等（2024）。*Long-form factuality in large language models*。NeurIPS（CCF A）。[正式出版页面](https://proceedings.neurips.cc/paper_files/paper/2024/hash/937ae0e83eb08d2cb8627fe1def8c751-Abstract-Conference.html)
35. Miao Xiong 等（2024）。*Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6733cf15e10e2cd1d59af033c3bb8507-Abstract-Conference.html)
36. Rongwu Xu 等（2024）。*Knowledge Conflicts for LLMs: A Survey*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2024.emnlp-main.486/)
37. Xinye Yang 等（2026）。*Large Language Models in Resolving Contextual Knowledge Conflicts*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2026.emnlp-main.918/)
38. Gal Yona 等（2024）。*Can Large Language Models Faithfully Express Their Intrinsic Uncertainty in Words?*。EMNLP（CCF B）。[正式出版页面](https://aclanthology.org/2024.emnlp-main.443/)
39. Yizhen Yuan 等（2026）。*Benchmarking LLM’s Capability in Reasoning over Conflicting Web References*。ACL（CCF A）。[正式出版页面](https://aclanthology.org/2026.acl-long.11/)
40. Muru Zhang 等（2024）。*How Language Model Hallucinations Can Snowball*。ICML（CCF A）。[正式出版页面](https://proceedings.mlr.press/v235/zhang24ay.html)
41. Hanning Zhang 等（2024）。*R-Tuning: Instructing Large Language Models to Say ‘I Don’t Know’*。NAACL（CCF B）。[正式出版页面](https://aclanthology.org/2024.naacl-long.394/)
42. Xinyu Zhou 等（2026）。*When Silence Is Golden: Can LLMs Learn to Abstain in Temporal QA and Beyond?*。ICLR（CCF A）。[正式出版页面](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7718914dfe7d5a657bf6261b5f431021-Abstract-Conference.html)
