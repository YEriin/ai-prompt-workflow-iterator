# ai-prompt-workflow-iterator

供 Agent 审查、诊断和迭代现有 AI 提示词、周期性或批处理任务、多步 Prompt 流水线与 Agent 工作流的 Skill。先找出需要改变的行为与直接根因，再选择能解决问题的最小改动，保护已有正确行为并明确区分预期效果与实测结果。

适用于无报错时的静态体检与精简重构，修复 Bad Case、幻觉与输出漂移，消除提示词膨胀和指令冲突，排查节点间误差传导、工具契约与编排问题，以及建立防退化回归评测。单纯执行提示词中的任务或润色普通文本时无需使用。

## 使用

下载或克隆本仓库，保留 `SKILL.md`、`agents/` 和 `references/` 的相对位置，按目标 Agent 的 Skill 安装方式导入整个目录。

```sh
git clone https://github.com/YEriin/ai-prompt-workflow-iterator.git
```

在支持 `$skill-name` 调用方式的环境中，可以这样使用：

```text
请用 $ai-prompt-workflow-iterator 检查这份提示词，做一次静态体检和精简重构，保留已有业务行为。

请用 $ai-prompt-workflow-iterator 分析这个 AI 任务的失败样例，定位首次偏离预期的位置，给出最小改动和回归用例。

请用 $ai-prompt-workflow-iterator 排查这个定时任务／多步 Agent 工作流的偶发漂移与重复执行问题，并设计验证方法。
```

任务中可提供现有 Prompt、平台或代码配置、失败样本、运行日志及可修改范围（如仅能改提示词、可改平台配置或可改代码与编排）；没有失败样本也可直接开展静态体检与精简重构。未经明确授权，Skill 不会修改线上任务或触发真实外部副作用，并会区分仅完成设计、已实施与已实测的结果。

## 内容

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill 入口、可修改范围判断、分层诊断、重构准则与交付约束 |
| [agents/openai.yaml](agents/openai.yaml) | 界面展示名称、简述与默认调用提示词 |
| [回归验证与迭代记录](references/regression.md) | 基线保存、独立选样、新旧版本对比、典型验收用例与长期维护记录 |

Skill 按任务读取相关参考文件，不要求额外安装运行依赖。包内业务情境为通用教学示例，不包含真实项目资料、凭据或执行脚本。
