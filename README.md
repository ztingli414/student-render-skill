# View to Render (Student Skill)

## Purpose
本 Skill 面向景观与建筑设计项目的空间表现阶段，用于根据已有的固定机位视图或设计底图（如平面、剖面、透视等），在保持原有轮廓与空间结构关系不变的前提下，生成材质、光影与人物氛围效果图。

- **适用场景**：已有源视图或模型底图，需要转换材质表现、调整光照氛围或补充人物活动。
- **不适用场景**：无源底图的纯概念方案生成、三维模型几何修改、工程结构计算或无关文字撰写。

## Requirements
- 支持 `.agents/skills/` 规范的 Agent 环境（如 Codex 或 Antigravity）。
- 当前环境已连接并授权可实际生成图像文件的工具（运行前需先确认工具实际可用；本仓库不包含任何个人 API Key 或账户凭证）。

## Skill Location
`.agents/skills/view-to-render/SKILL.md`

## Inputs and Outputs
- **必需输入**：源视图或设计底图（PNG/JPG，默认从 `examples/input/` 导入，如 `examples/input/source-view.png`）、图种及本轮目标表现要求（材质、光照或人物等）。
- **可选输入**：参考风格/材质图、指定需重点保护的构件清单、自定义输出路径。
- **输出位置**：默认导出保存至 `examples/output/`（如 `examples/output/run-01.png`，绝不写回 `examples/input/` 或覆盖原始底图）。

## How to Run
1. 将本仓库作为工作项目在 Agent 环境中打开。
2. 检查当前环境中的图像生成/编辑工具实际可用。
3. 将导出的源底图放入 `examples/input/`，使用 `$view-to-render`（或显式指定本 Skill）并提供输入底图与本轮表现要求。
4. 在 `examples/output/` 中打开生成的图片，核对轮廓与空间关系是否保持。

## Testing
测试记录与修订说明见 [`tests/test-log.md`](tests/test-log.md)（待放入实际项目底图运行后按真实结果填写）。

## Limitations and Sources
- **限制**：
  - 本 Skill 仅定义出图流程与核查规则，能否生成图片取决于当前运行环境是否具备真实可用的图像工具；
  - 生成式图像输出在局部纹理细节上存在随机性，验收以关键轮廓、构件位置与图种投影关系为准。
- **参考规范**：
  - [Agent Skills Specification](https://agentskills.io/specification)
  - [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)
