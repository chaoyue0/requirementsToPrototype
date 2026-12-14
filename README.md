# Requirements to Prototype Skills

本模块是一套从“业务需求”逐步演进到“高保真原型”的 Skill 工具链，目录结构同时兼容 **Antigravity Plugin** 与 **WorkBuddy Skill** 规范。

## 包含的子 Skill

1. **[requirement-structuring](./skills/requirement-structuring/SKILL.md)**：需求结构化，负责将模糊、非结构化的原始业务需求转化为精确、可测试的需求规格说明书。
2. **[low-fidelity-wireframe](./skills/low-fidelity-wireframe/SKILL.md)**：低保真线框图，负责根据结构化需求设计页面布局草图与信息架构。
3. **[high-fidelity-prototype](./skills/high-fidelity-prototype/SKILL.md)**：高保真原型图，负责将线框图转化为具有视觉规范与交互的高保真原型。

## 平台使用与发布

### 1. Antigravity（作为 Plugin 整体加载）
- **本机全局生效**：将整个 `requirementsToPrototype` 文件夹复制到 `~/.gemini/config/plugins/requirements-to-prototype/`。
- **团队项目共享**：将整个文件夹放到目标项目的 `.agents/plugins/requirements-to-prototype/` 下并提交到 Git。

### 2. WorkBuddy（按子 Skill 导入）
- **客户端上传**：将 `skills/` 下任意子目录（如 `skills/requirement-structuring/`）直接打包为 `.zip`（确保解压根目录包含 `manifest.json` 和 `SKILL.md`），在 WorkBuddy 的 **Skills 管理** 中点击“上传技能”导入。
- **本地调试**：直接将子 Skill 目录复制到 `~/.workbuddy/skills/` 或项目根目录下的 `.workbuddy/skills/`。
