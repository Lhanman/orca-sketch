# Orca Sketch

给 Codex 和 Orca 使用的中文图文与技术文档插件。用手绘图解释关系，用轻手绘表格比较细节，用生活类比把陌生概念讲清楚。

[下载 v1.0.0 安装包](https://github.com/Lhanman/orca-sketch/releases/download/v1.0.0/Orca-Sketch-1.0.0.zip) · [版本说明](https://github.com/Lhanman/orca-sketch/releases/tag/v1.0.0) · [查看技能入口](plugins/orca-sketch/skills/visual-docs/SKILL.md)

## 效果示例

> 全局搜索默认隐藏已归档笔记。过滤应该放在哪一层？画出数据怎么走，再对比两种做法对分页和总数的影响。

![手绘架构图与取舍表。权限检查和归档过滤先于分页与计数，列表和总数共用条件。](docs/architecture-example.png)

这张图使用假设场景。插件提供写作、绘图与排版指引，实际输出形式取决于客户端可用的制图和文档工具。

## 安装

需要支持 `codex plugin` 命令的 Codex 环境。两种方式任选一种。若已安装同名插件或已有 `orca-personal` 市场，先用 `codex plugin marketplace list` 查看现有来源，避免重复添加。

### 从 GitHub 安装

```sh
codex plugin marketplace add https://github.com/Lhanman/orca-sketch.git --ref v1.0.0
codex plugin add orca-sketch@orca-personal
codex plugin list --marketplace orca-personal --json
```

确认结果中 `orca-sketch@orca-personal` 的 `installed` 和 `enabled` 均为 `true`，然后打开新会话。

### 从 ZIP 安装

下载 [Orca-Sketch-1.0.0.zip](https://github.com/Lhanman/orca-sketch/releases/download/v1.0.0/Orca-Sketch-1.0.0.zip)，解压后按包内的「安装说明.txt」操作。保留 `orca-personal` 文件夹及其隐藏目录。需要校验时可对照 [SHA256SUMS.txt](https://github.com/Lhanman/orca-sketch/releases/download/v1.0.0/SHA256SUMS.txt)。

## 按需使用

技能入口为 `orca-sketch:visual-docs`。插件把规则分成 9 份参考文件，入口指示助手只读本次交付需要的部分。插件名称、简述等目录信息仍可能占用少量上下文。

如果希望各项目使用一致的触发条件，可将这一句合并进用户的全局 `AGENTS.md`，保留已有的其他设置。

```text
仅在需要输出图片、图表、原型、图文讲解或文档时，按需使用 orca-sketch:visual-docs 并只读相关模块。普通问答、仅读取资料和纯编码跳过。
```

### 可以这样提问

- **知识讲解**　用书桌上的复印件解释缓存，画一张图，再说明这份复印件什么时候会过时。
- **代码分析**　从搜索框追到数据库，画时序图，标出源码位置，分清哪些路径实际跑过、哪些只看过代码。
- **需求与排期**　把“包含已归档笔记”拆成验收条件，估算前后端工作量，用甘特图对比串行和并行的交付周期。

## 模块

**图解与讲义**　[手绘与交互](plugins/orca-sketch/skills/visual-docs/references/drawing.md) · [表格和数据图](plugins/orca-sketch/skills/visual-docs/references/tables.md) · [费曼式讲解与五种类比](plugins/orca-sketch/skills/visual-docs/references/explain.md)

**技术交付**　[需求分析](plugins/orca-sketch/skills/visual-docs/references/requirements.md) · [代码链路](plugins/orca-sketch/skills/visual-docs/references/code-path.md) · [架构方案](plugins/orca-sketch/skills/visual-docs/references/architecture.md) · [开发估时](plugins/orca-sketch/skills/visual-docs/references/estimate.md)

**报告与文档**　[调研、验收和复盘](plugins/orca-sketch/skills/visual-docs/references/reports.md) · [通用文档](plugins/orca-sketch/skills/visual-docs/references/document.md)

插件本身只包含技能指引和配置文件，不附带后台进程、外部服务或凭据。安装插件不会自动改写全局指令。
