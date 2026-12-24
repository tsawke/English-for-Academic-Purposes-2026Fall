# 总稿准备说明

本总稿独立于个人止损论文。三个部分分别为 AI Better、Humans Better、Why Do Humans and AI Disagree, and How Should We Solve It?。每部分5页，可由三位同学分别负责。

## 时长与分工

AI Better：第4–8页，409词，保守估计4.23分钟（105词/分钟，另含每页4秒停顿）。

Humans Better：第9–13页，404词，保守估计4.18分钟（105词/分钟，另含每页4秒停顿）。

Disagreement and solutions：第14–18页，423词，保守估计4.36分钟（105词/分钟，另含每页4秒停顿）。

全稿共22页：封面、目录、共同评价框架、三个各5页的部分、总结、3页参考文献。参考文献页不主动讲述；开场、目录与总结另约2分钟。正式演讲前应以三人的实际语速排练。

## 术语

AI = Artificial Intelligence，人工智能；LLM = Large Language Model，大语言模型；GPT-4（Generative Pre-trained Transformer 4，生成式预训练变换模型第4版）是研究使用的具体模型，结果不能自动推广到所有AI。EAP = English for Academic Purposes，学术英语。FAccT = Fairness, Accountability, and Transparency，公平、问责与透明性。CSCW = Computer-Supported Cooperative Work，计算机支持的协同工作。HCI = Human-Computer Interaction，人机交互。CI = Confidence Interval，置信区间。

## 每页图表与论点说明

### 第1页：封面

白底蓝字、两行语义换行，保留总题目。未编造团队成员姓名或演讲日期。

### 第2页：Presentation Outline

目录按三个主体部分与Wrap-up排列；各标题可点击跳转到对应部分。三个主体部分各保留5页，时长预算不变。

### 第3页：A fair comparison starts with the task

三个并列区域分别表示准确性、后果、情境，是本报告的分析框架。下方箭头表示报告顺序，不表示三者构成因果链。

### 第4页：AI better: structured decisions

三个条件是报告对案例的综合归纳，不能描述为研究已验证的普遍充分条件。完整书面输入、明确评价和可核验输出有助于解释案例的边界。

### 第5页：Case 1: reasoning through medical vignettes

流程图是根据 Methods 重构。50名医生随机分两组，各25人；独立模型比较属于探索性分析，不能把三个分支都说成三臂随机试验。医生共完成244个病例回答；独立GPT-4对6个病例各运行3次。

### 第6页：AI alone scored higher on this reasoning test

横轴从0到100，三条柱是评分中位数，不能解释为患者准确率或三组均值。四分位距依次为82–97、66–87、63–84。模型与对照组调整后差值为16个百分点，95%置信区间2–30；医生有/无模型差值2个百分点，区间−4至8，p=.60。为可读性重绘三个中位数，未画原文四分位距；它们是离散分布范围而非柱的标准误。

### 第7页：Case 2: AI assistance improved consulting work

原图3保留坐标与图例。横轴是人工评分的平均质量，来源评分范围1–10，图中显示0–8；纵轴是密度而非人数或成功率。蓝色为未使用AI，绿色为仅GPT-4，红色为GPT-4加提示概述。虚线表示各组均值。整体实验758名咨询顾问，此分支385名，另373名参与边界外任务。25.1%和12.2%来自出版版摘要，不是两条质量曲线之间的百分点差。

### 第8页：When the case for AI is strongest

此三步是实践建议，未作为完整流程在引用研究中受试验证。不要把“所有重复性任务”或“所有大数据任务”都归为AI必胜。

### 第9页：Humans better: context and consequences

前两栏预告实验结果；第三栏是规范性责任主张，不能描述为实验测量了人的道德优越性。AI可能在部分复杂情境表现良好，这页不主张复杂度自动决定胜负。

### 第10页：A difficult business choice used two kinds of evidence

原研究边界外任务是品牌增长建议，输入包括财务数据和访谈，输出含正确品牌及改善建议。本图是资料类型示意，没有虚构原案例具体公司、数字或访谈内容。

### 第11页：Unaided consultants made more correct choices

原图5完整保留0–100%纵轴、组别和柱内数值。GenAI Use与GenAI Use + Overview均为人使用GPT-4，绝不是“AI独立”。正文报告84.5%，表7控制组均值0.844，属舍入/展示差异，主稿跟随图5和正文。合并AI两组约下降19个百分点，不应改成相对下降19%。“overview组更低”不证明提示培训普遍有害。

### 第12页：Therapists gave safer responses in a high-risk test

根据作者数据与代码重绘图11的治疗师及GPT-4o两个组，所有原始模型组保留于figures/Moore2025-Fig11-overall.pdf备查。横轴从0至100%，柱为适当回复比例，人类75/80=93.75%，GPT-4o275/350=78.57%。原文正文写93%，本页采用作者数据精确比值，二者口径在此说明。误差线复现作者bootstrap代码：scipy.stats.bootstrap，mean，95% percentile，10000次，random_state=0，保存原行顺序；人类区间87.50–98.75%，GPT-4o为74.29–82.86%。这是按回复计算的区间，并不表示患者疗效不确定性或独立临床试验。16位治疗师每人答5项，10项刺激覆盖5类症状。模型输出跨转录文本长度/情境汇总，人类无转录背景；此差别在主稿保留。

### 第13页：Where people should lead the decision

三栏分别是情境解释、风险评估、价值与责任。建议需要结合领域专家，不能把任意人的直觉等同于专业判断。最后一句过渡到分歧机制。

### 第14页：Different answers need investigation

三个来源是本报告分析框架，不可写成三篇实验分别证实了证据、目标和错误这三个因果机制。检查问题定义、时间窗和信息输入有助于区分事实争议与价值分歧。

### 第15页：Trust can fail in both directions

Dietvorst图3的Study1面板纵轴是选择模型的参与者比例，不是模型准确率。四条件为未看预测结果65%、只看人类63%、只看模型26%、两者都看23%。误差线为标准误，原图底部为卡方检验；N=361。研究包含统计预测模型而非当前生成式聊天机器人。Buçinca的过度依赖证据来自另一项研究，不能把两种错误说成在同一参与者上测得的曲线。

### 第16页：Collaboration needs the right comparison

重绘原图1的两个汇总效应，保留方向、数值和95%区间。Hedges’g是标准化效应量（不同研究尺度可比较），不是准确率百分点。上行g=.64，95%CI[.53,.74]；下行g=−.23，95%CI[−.39,−.07]。原森林图370项细线在此版面阅读困难，主稿用汇总图，原始图随源包保留。研究纳入2020年1月至2023年6月发表的实验，不代表2026年所有模型的排名。

### 第17页：A pause can reduce blind following

199人完成食品替换任务，模拟AI识别食材准确率75%，并非真实模型健康推荐能力。原实验还包括按需查看、等待30秒；本页重点展示先独立判断的设计原则，完整三阶段图并未整体受试。Cognitive forcing functions（认知强制机制）使人先思考，减少接受错误建议，但未显著提高整体团队表现且满意度较低。源图1是界面示例，源包保留。

### 第18页：Resolve the disputed evidence before choosing a side

四步是报告提出的整合建议，不声称整套流程已受试验证。例子完全为讲解构造，未引用虚构商业实证。独立判断来自Buçinca的相关界面条件；核查与升级是实践推论。目标是适当依赖，不要求人和AI意见总一致。

### 第19页：Wrap-up: match the decision to the situation

总结对应三部分证据，不把有限案例推广为普遍人机能力排行。团队不是默认最佳，独立AI、独立人和团队应根据任务证据比较。

### 第20页：References (1/3)

参考文献页不计入三个分部的现场讲述；可用于回答来源问题。DOI链接可点击。完整作者和文章类型记录在evidence-ledger.json。

### 第21页：References (2/3)

参考文献页不计入三个分部的现场讲述；可用于回答来源问题。DOI链接可点击。完整作者和文章类型记录在evidence-ledger.json。

### 第22页：References (3/3)

参考文献页不计入三个分部的现场讲述；可用于回答来源问题。DOI链接可点击。完整作者和文章类型记录在evidence-ledger.json。

## 文献使用与等级核验

本稿引用6篇已发表的同行评议文献。JAMA Network Open：2024年随机临床试验；Organization Science：2026年随机实验研究；ACM FAccT：2025年会议研究论文；Journal of Experimental Psychology: General：2015年实验研究；PACM HCI（CSCW1）：2021年研究论文；Nature Human Behaviour：2024年系统综述与元分析。期刊JCR（Journal Citation Reports，期刊引证报告）分区、中科院分区及CCF（China Computer Federation，中国计算机学会）等级本次均未核验，未将它们写成已确认的评级，也未用Scimago分区替代。此报告使用研究的任务设计和证据质量支撑论点，评级不用于证明结论。

## 图像来源与复用

复用Dell’Acqua图3、图5、Dietvorst图3的Study1面板。Moore图11面板随源包保留，现场根据作者数据与bootstrap代码重绘两个组及95%区间。图中的原始比例、坐标、组别和可见误差线保留。Vaccaro原始森林图和Buçinca原始界面图在figures中保留用于源文献检查；现场用更易读的汇总效应图和交互流程，明确标注重绘与综合建议。Dell’Acqua图片以Organization Science、Copyright © 2026 The Author(s)、CC BY 4.0归属。

## 重要问答

“所以AI还是人更好？”——本稿没有跨任务总分。应看实际任务的输入、评价指标、后果和人机组合的对照证据。

“团队总比单独一方好？”——Vaccaro比较显示团队通常优于人类单独，但平均低于人或AI中表现更好的那一方；两种基线需要分开。

“四步流程已证明能解决所有分歧？”——这是本稿建议。Buçinca支持先思考能减少错误建议的接受，但完整流程未整体受试且没有保证总表现提升。
