# AI 产品竞品情报分析 Agent

一个基于 Dify Cloud 的竞品研究与报告交互项目。用户给定研究主题和竞品后，Research Workflow 规划问题、检索资料、检查证据覆盖度并生成 HTML 报告。Chatflow 连接研究结果，支持对报告提问和连续定点修改。

本仓库汇总项目的设计说明与实现材料。工作流截图和导出文件来自现有 Dify 应用，示例报告是一个独立运行产物。

## 项目要解决的问题

竞品研究需要在有限时间内完成资料检索、来源核对、横向比较和报告撰写。报告形成后，产品讨论又会带来追问与局部修改。这个 Agent 将研究拆为可检查的中间步骤，并在 Chatflow 会话中保存当前 HTML 报告，使后续修改基于最新版本。

## 已实现的产品能力

| 用户任务 | 实现 |
|---|---|
提出研究主题 | Planner 生成研究问题、搜索任务和覆盖清单 |
查找竞品资料 | Tavily Search 与迭代节点逐项检索，Evidence Extractor 提取可追溯证据 |
检查资料缺口 | Research Reviewer 判断覆盖情况，必要时进入补充检索 |
形成竞品报告 | 单品分析、横向比较、机会提炼、报告生成，输出完整 HTML5 |
讨论报告 | Chatflow 的 Answer 分支依据当前报告回复 |
修改报告 | Modify 分支返回完整新版 HTML，写回会话变量 report_html |
连续修改 | 下一轮读取上一轮写回的 report_html |

独立 Research Workflow 画布在成稿前接入 Research Reflection，用于检查主题一致性、结论与证据的匹配及产品机会的合理性。Chatflow 导出包内的研究依赖快照仍显示接入 Reflection 前的路径。公开端是否已同步，需要在展示时按发布版本和运行轨迹核对。

## 验证案例

研究主题是 AI 会议纪要产品，目标竞品为飞书妙记、讯飞听见和通义听悟。项目作者报告了一次包含九章、十六个参考来源的案例，以及连续两轮修改保留前轮结果的测试。

本仓库提供的 [HTML 示例报告](examples/ai-meeting-notes-report.html) 可独立在浏览器打开。**这份文件实际含九章、十四条参考资料**，与上述十六条来源的案例记录属于不同产物，因此此处按文件实际内容标注。仓库没有汇总跨主题成功率、A/B 结果或单位成本。

## 架构和工作流

![系统架构](assets/architecture/agent-architecture.png)

- [研究数据流详图](assets/architecture/research-dataflow.png)
- [可编辑 draw.io 架构源文件](assets/architecture/agent-architecture.drawio)
- [Research Workflow 完整画布](assets/workflows/research-workflow.png)
- [证据回审与补充研究局部](assets/workflows/research-evidence-review.png)
- [Reflection 与报告输出局部](assets/workflows/research-reflection-report.png)
- [Chatflow 完整画布](assets/workflows/chatflow.png)

## 文档与 Dify 导出

- [完整 PRD（V3）](docs/PRD.md) · [Word 原稿](docs/PRD.docx)
- [Research Workflow Prompt 与结构化输出](docs/prompts/research-workflow.md)
- [Chatflow Prompt 与结构化输出](docs/prompts/chatflow.md)
- [Research Workflow Dify 导出包](dify/research-workflow.ifpkg) · [可读 YAML](dify/research-workflow.yaml)
- [Chatflow Dify 导出包](dify/chatflow.ifpkg) · [可读 YAML](dify/chatflow.yaml)

`.ifpkg` 是从 Dify Studio 导出的应用包，Chatflow 导出包包含它所引用的研究流程快照。YAML 用于审阅节点与变量配置。导入其他 Dify 环境时，需要自行配置对应模型服务与 Tavily 工具凭据。

## 在线入口

- [Research Workflow](https://udify.app/workflow/IBpp23DGjS4Ia4us)
- [Chatflow](https://udify.app/chat/cimLpAcgDfyO6JRw)

## Demo

- [可点击 Demo 页面](demo/index.html)：浏览报告、Answer、第一次修改和连续修改的真实运行截图
- [Demo 使用说明](demo/README.md)

## 项目状态

已完成 Dify 工作流搭建、HTML 报告生成、Answer / Modify 分支和连续两轮修改案例。PRD 中的质量评估、A/B 对照及 Token 成本测算属于下一步验证计划，尚无实验结果。
