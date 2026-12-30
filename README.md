# agent-task-resume

让 AI 项目任务在中断后，根据实际状态继续工作。

第一版为可审阅的 Skill 与评测设计初稿。尚未开展真实模型对照实验，不声称提高成功率或节省固定比例的 token。

## 使用

将 `skills/task-resume/` 放入所用代理支持的技能目录，或明确要求代理读取其中的 `SKILL.md`。具体安装路径和自动触发能力取决于宿主；本项目尚未验证各宿主的自动加载行为。

首次使用时，将 `skills/task-resume/assets/TASK-HANDOFF.md` 复制到目标项目，填写当前任务状态。恢复时可以说：

> 使用 task-resume 接续任务，先核对记录和实际状态，保留正确修改，从未完成处继续并验证结果。

对于支持 `AGENTS.md` 的宿主，可以将 `examples/AGENTS-snippet.md` 的规则合并到现有文件，不要覆盖原规则。

## 组成

- `skills/task-resume/SKILL.md`：检查断点、继续执行和保存检查点的流程。
- `skills/task-resume/assets/TASK-HANDOFF.md`：项目状态模板。
- `docs/evaluation.md`：对照实验、成本计算及评分规范。
- `evals/scenarios.json`：首批场景设计清单，不是已实现的可执行基准。

Skill 定义流程，Markdown 保存状态，评测验证效果。插件属于后续可选适配层：只有在需要宿主事件、自动快照或跨项目管理时才增加。

## 边界

无法恢复模型未输出的内部状态，也不保证突然中断前最后一次记录已落盘。记录可能过时；恢复时必须核验相关文件、进程或外部回执。对话撤回不代表文件或外部操作已撤销。

实际项目记录默认保持本地，不提交密钥、私人对话、客户资料或未经授权的代码。示例和评测采用合成数据。

## 开发路线

1. 审阅流程与模板，在隔离的示例项目中手动演练。
2. 实现场景夹具、事件记录器、独立评分器和模型运行适配器。
3. 固定实验版本，进行小规模配对对照，公开失败案例及完整成本。
4. 在独立任务族上评估，再考虑插件和模型微调。

欢迎提交可复现的接续失败案例。请提供合成最小示例、任务目标、中断点、预期与实际行为，并移除个人信息。

## 参考

- [Agent Skills 开放规范](https://github.com/agentskills/agentskills)
- [Inspect 的任务组织](https://inspect.aisi.org.uk/tasks)
- [Inspect 的评分机制](https://inspect.aisi.org.uk/scorers)

MIT License，见 LICENSE。
