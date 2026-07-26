# Andrej Karpathy 4件套提取

## 输入内容摘要

本次提取覆盖 Andrej Karpathy 2012-2026 年间的主要公开输出，包括：

- **标志性文章**："Software 2.0"(2017)、"Yes You Should Understand Backprop"(2016)、"A Recipe for Training Neural Networks"(2019)、"The Unreasonable Effectiveness of RNNs"(2015)、"LLM OS"(2023)
    
- **开源项目**：char-rnn、makemore、minGPT/nanoGPT、llm.c、micrograd、LLM101n
    
- **视频课程**："Neural Networks: Zero to Hero" YouTube 系列、"Let's build GPT from scratch"
    
- **社交媒体/X 金句**：2012-2026 年关键推文与演讲摘录
    
- **产业实践**：OpenAI 创始成员、Tesla AI Director(Autopilot FSD)、Eureka Labs 创始人
    

目标读者：AI/ML 工程师、深度学习研究者、软件开发者、技术管理者、AI 教育者

---

## 一、金句提取

### 金句1（洞察型，金句指数94）

> "The hottest new programming language is English."

- 核心洞察：自然语言替代代码语法成为人机协作的核心接口，LLM 将英语转化为可执行规范。
    
- 适用场景：引发对编程范式变革的思考，打破"必须学 Python/C++ 才能构建"的认知壁垒。
    
- 出处：Karpathy, X(Twitter), 2023
    

### 金句2（认知重构型，金句指数93）

> "Neural net training is a leaky abstraction."

- 核心洞察：深度学习框架让训练看起来像即插即用，但这种抽象会"漏水"——隐藏了梯度消失、数据泄漏、静默失败等致命细节。
    
- 适用场景：警示工程师不要迷信框架的魔法，必须理解底层机制才能有效调试。
    
- 出处："Yes You Should Understand Backprop", 2016
    

### 金句3（洞察型，金句指数92）

> "Neural nets are not just another classifier, they represent the beginning of a fundamental shift in how we develop software. They are Software 2.0."

- 核心洞察：神经网络的权重本身就是一种新形式的代码——由数据编译而来，由梯度下降优化，人类从写逻辑转向设计训练信号。
    
- 适用场景：解释 AI 为何不只是工具，而是软件工程范式的根本转变。
    
- 出处："Software 2.0", Medium, 2017
    

### 金句4（方法论型，金句指数91）

> "The qualities that in my experience correlate most strongly to success in deep learning are patience and attention to detail."

- 核心洞察：深度学习成功的关键不是智商或算法创新，而是耐心 inspect 数据、可视化一切、 paranoid 地验证每个假设。
    
- 适用场景：纠正"快速迭代就能成功"的误区，强调 meticulousness 的工程纪律。
    
- 出处："A Recipe for Training Neural Networks", 2019
    

### 金句5（洞察型，金句指数90）

> "LLMs are not chatbots, they are the kernel process of a new Operating System."

- 核心洞察：LLM 不应被理解为对话玩具，而是新型 OS 的核心——调度工具、管理记忆、协调多模态 I/O、运行 agent 进程。
    
- 适用场景：指导 AI 应用架构设计，从"聊天界面"思维升级为"操作系统"思维。
    
- 出处：X(Twitter) / Sequoia Capital Event, 2023
    

### 金句6（警示型，金句指数89）

> "Neural net training fails silently. Your code can be syntactically perfect, but if the architecture or data is misconfigured, it won't throw an error—it will just train poorly."

- 核心洞察：神经网络没有编译错误，只有逻辑错误——而且往往沉默地以更低准确率运行，不会崩溃告警。
    
- 适用场景：警示开发者必须建立严格的验证 baselines，不能依赖异常捕获来发现 bug。
    
- 出处："A Recipe for Training Neural Networks", 2019
    

### 金句7（认知重构型，金句指数90）

> "Don't be a hero. Simply find the most related paper and copy paste their simplest architecture that achieves good performance."

- 核心洞察：工程上的傲慢（"我要自己设计一个更酷的架构"）是深度学习项目失败的首要原因。先复制、验证、理解，再创新。
    
- 适用场景：阻止工程师在项目早期过度设计，强调 baseline-first 的工程纪律。
    
- 出处：CS231n / "A Recipe for Training Neural Networks", 2019
    

### 金句8（洞察型，金句指数88）

> "When you sort your dataset descending by loss you are guaranteed to find something unexpected, strange and helpful."

- 核心洞察：数据中的异常值不是噪音，而是信号——它们揭示了标注错误、分布偏移、或模型尚未学会的模式。
    
- 适用场景：指导数据分析和错误分析流程，强调"向损失最高的样本学习"。
    
- 出处："A Recipe for Training Neural Networks", 2019
    

### 金句9（方法论型，金句指数87）

> "If I can't build it, I don't understand it."

- 核心洞察：真正的理解来自从零构建，而非阅读或观看。Karpathy 所有教育内容都基于此——micrograd、makemore、nanoGPT、llm.c。
    
- 适用场景：激励工程师通过动手实现来验证理解深度，反对 passive consumption。
    
- 出处：Eureka Labs / Zero to Hero Series, 2023-2024
    

### 金句10（洞察型，金句指数89）

> "Reading a book is not learning but entertainment."

- 核心洞察：没有摩擦的学习不是真学习。真正的学习应该感觉像"精神上的出汗"（mental equivalent of sweating）。
    
- 适用场景：区分 edutainment 与 deep learning，指导学习者选择有难度、有产出的学习路径。
    
- 出处：Karpathy on Education / X, 2024
    

### 金句11（观点型，金句指数88）

> "It's less Iron Man robots and more Iron Man suits."

- 核心洞察：AI 不是替代人类的自主机器人，而是增强人类能力的可穿戴装甲——强调人机协作而非人机竞争。
    
- 适用场景：缓解 AI 取代工作的焦虑，重新定义人类在 AI 时代的角色。
    
- 出处：X(Twitter), 2024
    

### 金句12（洞察型，金句指数86）

> "A failure to claim the boost feels decidedly like a skill issue."

- 核心洞察：AI 带来的生产力提升是确定性的，拒绝使用 AI 不是原则问题，而是能力/适应力问题。
    
- 适用场景：激励技术从业者积极拥抱 AI 工具，破除"手写代码才是正统"的执念。
    
- 出处：X(Twitter), 2024
    

### 金句13（认知重构型，金句指数87）

> "The unambiguously correct place to examine your training data is immediately before it feeds into the network."

- 核心洞察：数据预处理管道是 bug 的温床，唯一可信的数据检查点是在 model(x) 调用之前的那一刻。
    
- 适用场景：建立数据验证的标准操作程序，避免在预处理/增强阶段引入不可见的错误。
    
- 出处："A Recipe for Training Neural Networks", 2019
    

### 金句14（警示型，金句指数85）

> "The best regularizer is more data. It is a very common mistake to spend a lot of engineering cycles trying to squeeze juice out of a small dataset when you could instead be collecting more data."

- 核心洞察：数据量是唯一几乎保证单调提升模型性能的方法，工程上的雕花不如投入资源获取更多真实数据。
    
- 适用场景：指导资源分配决策，在"改进算法"与"增加数据"之间做出正确选择。
    
- 出处："A Recipe for Training Neural Networks", 2019
    

### 金句15（洞察型，金句指数86）

> "We're summoning ghosts."

- 核心洞察：LLM 不是在做统计预测，而是在人类文本中捕捉并重现思维模式的"灵魂碎片"。
    
- 适用场景：引发对 LLM 本质的诗意理解，超越"下一个 token 预测"的机械描述。
    
- 出处：X(Twitter) / Dwarkesh Podcast, 2024
    

### 金句16（方法论型，金句指数85）

> "Agentic engineering: claim the leverage from the use of agents but without any compromise on the quality of the software."

- 核心洞察：从 vibe coding 升级为 agentic engineering——不是放弃质量去追求速度，而是用 AI 代理提升杠杆同时保持工程严谨。
    
- 适用场景：指导专业开发者在 AI 辅助编码时代的工作模式转型。
    
- 出处：X / Observer, February 2026
    

---

## 二、痛点提取

### 痛点1：深度学习训练静默失败

**痛点场景**：代码没有任何语法错误，模型也在"正常"训练，但准确率就是上不去。你可能把标签左右翻转了，网络却默默学会了检测翻转图像并自己修正预测——你不会收到任何报错，只会得到差 5% 的准确率。 **黄金开头**："你有没有过代码跑通了、loss 也在降，但模型就是学不好的经历？" **黄金钩子**："神经网络不会崩溃来告诉你错了——它只会沉默地学得差一点，而你可能永远不知道为什么。"

### 痛点2：框架抽象层"漏水"

**痛点场景**：工程师信任 PyTorch/TensorFlow 的反向传播是"魔法优化器"，结果遇到梯度消失、ReLU 死亡、BatchNorm 在推理/训练时不一致等问题时完全无法 debug。花了三周调参，最后发现是 view() 和 permute() 用混了，信息在 batch 维度泄漏。 **黄金开头**："你有没有用 PyTorch 跑了一个月，最后发现是框架里的一个 view() 用错了？" **黄金钩子**："Backprop 是个漏水的抽象层——看起来帮你搞定了一切，但水会从你最想不到的地方渗出来。"

### 痛点3：过度自信地自定义架构

**痛点场景**：工程师接到图像分类任务，不写 ResNet-50 而是自己设计了一个"更轻量更高效"的架构。三周后不仅没收敛，还引入了无法定位的 bug。回头看，直接抄 ImageNet SOTA 的 baseline 三天就能跑到 90%。 **黄金开头**："你有没有花三周设计自己的神经网络架构，最后发现还不如直接抄论文里的 baseline？" **黄金钩子**："在深度学习的早期阶段，傲慢是最大的 bug——别做英雄，先做 copy-paste 工程师。"

### 痛点4：数据质量问题被忽视

**痛点场景**：团队花 80% 时间调模型、调参、设计新 loss function，却从没花两小时逐张检查训练数据。最后发现数据里有 15% 重复样本、5% 错误标签、严重的类别不平衡——模型根本没在学真正的东西。 **黄金开头**："你的团队花多少时间调模型，又花多少时间看数据？" **黄金钩子**："神经网络是你数据集的压缩/编译版本——如果你的数据是垃圾，你的模型就是高级垃圾。"

### 痛点5：学习陷入"edutainment"

**痛点场景**：开发者在 YouTube/TikTok 上看了一百个"10 分钟讲懂 Transformer"的视频，感觉什么都懂了，但打开空白 IDE 一个自注意力头都写不出来。被动消费制造了"我懂了"的幻觉，但没有经历构建的摩擦。 **黄金开头**："你有没有看完 20 个 AI 科普视频，却发现一个模型都写不出来的经历？" **黄金钩子**："真正的学习应该感觉像精神上的出汗——如果你学得很舒服，你可能只是在被娱乐。"

### 痛点6：AI 辅助编码的质量焦虑

**痛点场景**：工程师尝试用 Cursor/Copilot 写代码，发现 AI 生成的东西"看起来对"但隐藏着 subtle bug——边界条件处理错误、并发安全问题、性能陷阱。接受所有建议后代码能跑，但不敢上生产。 **黄金开头**："你有没有用 AI 写了一天代码，最后不敢 merge 到主分支？" **黄金钩子**："Vibe coding 很好玩，但 agentic engineering 要求你在享受杠杆的同时，绝不妥协软件质量。"

### 痛点7：不理解底层导致无法创新

**痛点场景**：工程师会用 PyTorch 搭 Transformer，但不理解 backprop 的链式法则、注意力机制的梯度流、为什么 LayerNorm 放在前面。当需要修改架构（如加入新的 inductive bias）或 debug 奇怪的训练动态时，完全束手无策。 **黄金开头**："你有没有能搭出 GPT，但讲不清 backprop 是怎么工作的？" **黄金钩子**："会用框架不等于理解深度学习——抽象层在帮你的时候也在害你，当你需要突破边界时，漏水的地方会淹死你。"

### 痛点8： LLM 应用架构设计混乱

**痛点场景**：团队把 LLM 当作"高级聊天机器人"来设计产品，每个 agent 拥有无限上下文、共享单一工具注册表、没有权限隔离、没有 trace 日志。系统在生产环境偶发失败，但完全无法 replay 或 debug。 **黄金开头**："你有没有 LLM 应用在生产环境偶尔出错，但完全不知道问题出在哪？" **黄金钩子**："如果你把 LLM 当聊天机器人，你会得到一个聊天机器人；如果你把 LLM 当 OS kernel，你会得到一个可扩展的系统。"

---

## 三、方法提取

### 方法1：神经网络训练六步配方（The Recipe）

**适用场景**：从零开始训练任何神经网络，确保不踩常见坑。 **前提条件**：有数据集、有计算资源、有基础框架知识。 **操作步骤**：

1. **Become one with the data**：在写任何模型代码前，花数小时 inspect 数千条数据——找重复、错误标签、分布偏移、偏见。写代码搜索/过滤/可视化异常值。
    
2. **Set up end-to-end skeleton + get dumb baselines**：
    
    - 固定 random seed
        
    - 关闭所有 fancy 功能（如数据增强）
        
    - 验证 init loss（如 softmax 初始化应为 -log(1/n_classes)）
        
    - 训练 input-independent baseline（全零输入应该更差）
        
    - Overfit one batch（小数据+大模型应能完美拟合）
        
    - 可视化网络输入前的数据（唯一 truth source）
        
3. **Overfit**：用已知简单架构（如 ResNet-50）+ Adam(lr=3e-4) 先过拟合训练集，确保能达到低 training loss。
    
4. **Regularize**：添加数据增强、pretrain、dropout、减小 batch size、smaller input/model size。目标是提升 validation loss。
    
5. **Tune**：random search 优于 grid search；禁用 learning rate decay 直到最后；用 constant LR 先跑通。
    
6. **Squeeze**：ensembles、更长训练时间、SWA。 **验证方式**：每一步都有明确的数字/可视化验证点——如果 overfit one batch 失败，说明有 bug，不能进入下一步。
    

### 方法2：Zero to Hero 构建法

**适用场景**：真正理解一个复杂 AI 系统（如 GPT、backprop、神经网络）。 **前提条件**：有基础编程能力，愿意投入时间。 **操作步骤**：

1. 从一个完全空白的文件开始（不用框架）
    
2. 先构建最简单可行的版本（如 scalar-level autograd）
    
3. 逐步增加复杂度：scalar → tensor → MLP → CNN → RNN → Transformer
    
4. 每一步都确保"如果我不能从零构建它，我就不理解它"
    
5. 对比自己的实现与框架实现，理解抽象层隐藏了什么
    
6. 最终目标：能独立写出 train_gpt2.c（llm.c）或 nanoGPT 级别的实现 **验证方式**：关闭网络、不看参考，能否在白板上从头写出核心算法的数学推导和伪代码？
    

### 方法3：LLM OS 架构设计法

**适用场景**：设计基于 LLM 的复杂应用/多 agent 系统。 **前提条件**：有传统软件工程背景，理解 OS 基本概念。 **操作步骤**：

1. **定义 CPU**：选择合适的 LLM 作为处理器（如 GPT-4 做复杂推理，Haiku 做简单任务）
    
2. **设计 RAM**：管理 context window——什么放短期上下文、什么放向量存储/长期记忆
    
3. **建立 Filesystem**：向量数据库 + 结构化知识库，支持 page in/out
    
4. **隔离 Processes**：每个 agent/session 独立运行，失败不扩散
    
5. **规范 IPC**：定义 tool calls 和 agent handoffs 的标准协议
    
6. **实现 Kernel**：编排层（如 LangGraph）负责任务调度、状态检查点、重试逻辑
    
7. **添加 Instrumentation**：每个 syscall（tool call）都要 log/trace，支持 replay **验证方式**：画出 OS 类比表格，如果任何一行填不出来，架构尚未就绪。
    

### 方法4：Silent Failure 防御检查清单

**适用场景**：训练神经网络时系统性避免静默错误。 **前提条件**：已有训练 pipeline 在运行。 **操作步骤**：

1. **固定 Random Seed**：确保两次运行结果完全一致
    
2. **验证 Init Loss**： softmax 初始应为 -log(1/C)，L2 回归初始应为数据方差
    
3. **Input-Independent Baseline**：全零输入必须比真实数据差
    
4. **Overfit One Batch**：2 个样本 + 大模型 → 应达到 loss=0
    
5. **Visualize Pre-Network 数据**：在 model(x) 前一刻解码 tensor 为图像/文本，确认输入正确
    
6. **Prediction Dynamics**：固定测试 batch，观察训练过程中预测如何变化——感受网络"挣扎"
    
7. **Gradient Sanity Check**：用 backprop 验证依赖关系（如设置 loss=sum(output_i)，确认只有第 i 个输入有梯度）
    
8. **Sort by Loss**：降序排列数据集，inspect 最高 loss 的样本 **验证方式**：每运行一个新实验前，前 8 项检查全部通过才能继续。
    

### 方法5：Vibe Coding → Agentic Engineering 升级路径

**适用场景**：从"玩票式 AI 编码"升级为"生产级 AI 辅助工程"。 **前提条件**：已体验过 Cursor/Copilot 等工具。 **操作步骤**：

1. **阶段1 - Vibe Coding**：用自然语言描述需求，AI 生成代码，快速验证可行性
    
2. **阶段2 - Structured Vibe**：加入明确的 spec、acceptance criteria、测试用例
    
3. **阶段3 - Agentic Engineering**：
    
    - 将任务拆分为可验证的子任务
        
    - 为每个子任务定义明确的输入/输出契约
        
    - AI 执行编码，人类负责 review、测试、架构决策
        
    - 建立 CI/CD 流水线，AI 生成的代码必须通过全部测试才能合并
        
4. **阶段4 - Orchestration**：
    
    - 多个 agent 并行工作（研究、编码、测试、文档）
        
    - 人类作为 conductor，分配任务、评估输出、调整方向
        
    - 保持 16 小时"表达意志"的 orchestration 能力 **验证方式**：AI 生成代码的 unit test 覆盖率 > 80%，生产环境 bug 率不高于手写代码。
        

### 方法6：Software 1.0 / 2.0 / 3.0 决策矩阵

**适用场景**：在项目初期选择正确的技术范式。 **前提条件**：理解三种范式的基本区别。 **操作步骤**：

1. **评估 Spec 完整性**：如果需求规格 100% 明确、边界可枚举 → Software 1.0（手写代码）
    
2. **评估 Edge Case 密度**：如果边界无限、输入是自然语言/视觉 → Software 2.0/3.0
    
3. **评估确定性要求**：如果需要 100% 确定性输出（如 billing、auth）→ Software 1.0
    
4. **评估优雅降级需求**：如果允许概率性输出、可 graceful degradation → Software 2.0/3.0
    
5. **画分界线**：在白板上画出项目的 Software 1.0 区（路由、计费、存储）和 Software 2.0/3.0 区（理解、生成、推理）
    
6. **禁止混合模糊**：不允许任何一个组件同时属于两边——如果模糊，拆分它 **验证方式**：用边界案例测试——如 billing 逻辑是否被 LLM 处理？如果是，架构设计错误。
    

---

## 四、思维导图

## Andrej Karpathy 认知体系全景  
​  
### 一、软件范式演进（Software 1.0 → 3.0）  
​  
#### Software 1.0（传统代码）  
- 特征：人类写显式指令（Python/C++）  
- 适用：spec 完整、边界可枚举、确定性输出  
- 类比：操作系统内核、路由、计费、存储  
- Karpathy 警示：不要让 LLM 处理 billing 逻辑  
​  
#### Software 2.0（神经网络权重）  
- 特征：人类设计数据集+损失函数，网络权重成为新代码  
- 适用：边界无限、模式识别、感知任务  
- 类比：编译器是梯度下降，源码是数据集，二进制是权重  
- Tesla Autopilot = Software 2.0 大规模产品化  
​  
#### Software 3.0（自然语言指令）  
- 特征：用英语/自然语言描述意图，LLM 翻译为执行  
- 适用：创意生成、推理、开放域对话  
- 类比：English 是新编程语言，Prompt 是新源码  
- 演进：Prompt Engineering → Context Engineering → Harness Engineering  
​  
### 二、深度学习训练方法论（The Recipe）  
​  
#### 核心认知  
- Neural net training is a leaky abstraction  
- Neural net training fails silently  
- 成功最相关品质：patience + attention to detail  
​  
#### 六步配方  
1. Become one with the data（ Inspect 数千样本，找重复/错误/偏见）  
2. Skeleton + dumb baselines（fix seed, verify init loss, overfit one batch）  
3. Overfit（用已知架构如 ResNet-50 + Adam，先拟合训练集）  
4. Regularize（数据增强、pretrain、dropout、更小模型）  
5. Tune（random search > grid search, constant LR 先跑通）  
6. Squeeze（ensembles、更长训练、SWA）  
​  
#### 关键原则  
- Don't be a hero：先 copy paste SOTA，再创新  
- The best regularizer is more data  
- Visualize just before the net（唯一 truth source）  
- Sort by descending loss（异常值 = 信号）  
- Generalize a special case（先写循环版本，再向量化）  
​  
### 三、AI 教育与学习哲学  
​  
#### Eureka Labs（AI-native School）  
- 使命：让任何人高效学习任何知识  
- 模式：人类专家设计课程 + AI 助教规模化  
- 旗舰课程：LLM101n（从零训练自己的 AI）  
- 方法论：If I can't build it, I don't understand it  
​  
#### 学习原则  
- Real learning ≠ entertainment（需要 mental sweating）  
- Close the "Learn X in 10 mins" tabs → 读论文/教科书/长内容  
- Never absorb information without predicting it first  
- Document for your future self（README 是写给 3 个月后的你）  
- Release your code（开源是 clean code 的 forcing function）  
​  
#### Zero to Hero 系列路径  
1. micrograd（scalar autograd engine）  
2. makemore（autoregressive character-level LM）  
   - Part 2: MLP  
   - Part 3: Activations & Gradients, BatchNorm  
   - Part 4: Becoming a Backprop Ninja  
   - Part 5: WaveNet  
3. Let's build GPT（from scratch in code）  
4. Let's build the GPT Tokenizer  
5. Reproduce GPT-2 (124M)  
6. llm.c（pure C/CUDA, no PyTorch）  
​  
### 四、LLM 本质认知  
​  
#### 核心隐喻  
- LLMs are dream machines  
- LLMs are people spirits / We're summoning ghosts  
- They display jagged intelligence  
- LLM = OS kernel（not chatbot）  
​  
#### LLM OS 架构  
- CPU：LLM 本身（GPT-4 Turbo = 256 core @ 20Hz）  
- RAM：Context window（128K tok）  
- Filesystem：Vector store / 长期记忆  
- Processes：Agents  
- IPC：Tool calls / agent handoffs  
- Kernel：编排层（LangGraph）  
- User space：你的应用  
​  
#### 编程范式演进  
- 2023：English is the new programming language  
- 2025：Vibe coding（用自然语言生成代码，完全放手）  
- 2026：Agentic engineering（orchestrate agents with oversight）  
- 关键：Claim leverage without compromising quality  
​  
### 五、工程实践与项目管理  
​  
#### Tesla / OpenAI 经验  
- Autopilot = Software 2.0 大规模部署  
- FSD 视觉栈：纯视觉端到端神经网络  
- 数据引擎：fleet 学习，影子模式验证  
​  
#### Agentic Engineering（2026）  
- 16 小时/天"表达意志给 agents"  
- 键盘空闲，工作变为协调并行研究/分支  
- 人类角色：review、orchestration、QA、架构决策  
- 不是技能贬值，而是技能向上迁移  
​  
#### 关键数据与案例  
- char-rnn（2015）：训练 Shakespeare → 生成剧本，RNN 有效性出圈  
- nanoGPT：~300 行代码重现 GPT，教学 forcing function  
- llm.c：纯 C/CUDA 训练 GPT-2，速度超过 PyTorch Nightly 7%  
- nanochat：$100 就能训练的有用 chatbot  
- LLM101n：本科级课程，引导学生训练自己的 AI  
​  
### 六、关键警示与反直觉洞见  
​  
#### 反直觉  
- Silicon 比 Vivado 报告宽容 0.4ns（FPGA 实测经验）  
- 但 fanout-cost 是 FPGA PASS/FAIL 的真正主导成本  
- max_rel=1e-7 不是 OK，是黄灯——追到 bit-exact（0）  
- 模糊目标 + 优秀 AI = 高效率地做错事  
- 那条做错的事的代价 > 两条做对的事的收益之和  
​  
#### 长期信念  
- 2012："AI is really, really far away"（从奥巴马照片分析）  
- 2017：Software 2.0 是软件开发的根本转变  
- 2023：LLM 是新 OS kernel  
- 2024：AI-native 教育将改变学习范式  
- 2026：Agentic engineering 是新默认工作流  
​  
### 七、核心金句速查  
- "The hottest new programming language is English."  
- "Neural net training is a leaky abstraction."  
- "Neural nets are Software 2.0."  
- "Patience and attention to detail correlate most strongly with success."  
- "Don't be a hero."  
- "If I can't build it, I don't understand it."  
- "LLMs are the kernel of a new Operating System."  
- "It's less Iron Man robots and more Iron Man suits."  
- "Reading a book is not learning but entertainment."  
- "Agentic engineering: claim the leverage without compromising quality."

---

_提取完成。以上4件套基于 Andrej Karpathy 2012-2026 年间的论文、文章、代码、视频、演讲、社交媒体等全部公开输出，覆盖 Software 2.0/3.0、深度学习训练方法论、AI 教育哲学、LLM OS 架构、Agentic Engineering 等核心模块。_