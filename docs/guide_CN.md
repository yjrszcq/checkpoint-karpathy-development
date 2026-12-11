# 使用指南

[English](guide.md) | [项目首页](../README_CN.md)

## 安装

一键安装，交互选择 harness 和安装范围：

```bash
curl -fsSL https://raw.githubusercontent.com/yjrszcq/checkpoint-karpathy-development/main/install.sh | bash
```

也可以直接指定 harness：

```bash
curl -fsSL https://raw.githubusercontent.com/yjrszcq/checkpoint-karpathy-development/main/install.sh | bash -s -- --harness codex --scope user
```

### Harness 参数对应表

| Harness | `--harness` 参数值 |
|---|---|
| Claude Code | `claude` |
| Codex | `codex` |
| Pi | `pi` |
| Oh My Pi | `ohmypi` |
| Antigravity | `antigravity` |
| Cursor | `cursor` |
| DeepSeek Harness | `deepseek` |
| Gemini CLI | `gemini` |
| OpenCode | `opencode` |
| Shared (.agents/skills) | `shared` |
| Custom | `custom` |

多个 harness 可写为 `--harness claude,cursor`；项目级安装使用 `--project /path/to/project`。本地仓库可运行 `bash install.sh --harness codex --source .`。

Codex 用户级安装默认使用 `$CODEX_HOME/skills`，未设置或为空时使用 `~/.codex/skills/`；Codex 项目级安装使用 `.codex/skills/`，不受 `CODEX_HOME` 影响；需要 `.agents/skills/` 时选择 `shared`。`--skills-dir` 可覆盖两种安装位置，已有安装不会自动迁移。

菜单第一项为 `Shared (.agents/skills)`，在目标选择处直接回车默认选中它，安装到共享目录：用户级为 `~/.agents/skills/`，项目级为项目根目录下的 `.agents/skills/`。命令行使用 `--harness shared --scope user` 或 `--harness shared --project /path/to/project`。共享选项不受 `CODEX_HOME` 影响，供支持读取该目录的 Agent 使用；可与其他目标一起选择，相同目的地仅安装一次。

在交互菜单选择 `custom`，即可手动输入技能目录；也可使用参数 `--harness custom --skills-dir /实际路径/skills`。安装器会在该目录下创建 `checkpoint-karpathy-development/`。

### 让 agent 帮你安装

把仓库链接和安装要求一起发给 agent，例如：

```text
请按照仓库中的 INSTALL.md，为我安装这个技能：
https://github.com/yjrszcq/checkpoint-karpathy-development
```

未指定 harness 时默认安装到 Shared；未指定范围时默认用户级，安装位置为 `~/.agents/skills/checkpoint-karpathy-development/`。也可以明确指定 harness、项目级安装或自定义路径。

[INSTALL.md](../INSTALL.md) 提供 agent 安装流程、支持路径、自定义目录、更新、备份和验证说明。安装源统一为根目录的 `SKILL.md`、`LICENSE` 和完整 `references/`、`scripts/`、`assets/`；已有安装先备份到技能扫描目录之外。

安装后重启 harness 或重新加载技能，再要求它使用 `checkpoint-karpathy-development` 处理你的目标。

## 核心思路

### 何时启用

用户明确要求使用时启用，即使任务很小；明确要求不使用（包括项目级禁用）时优先遵从。用户未提及技能时，Agent 可判断完整路线图、检查点、里程碑复核及可恢复上下文是否能实质帮助当前任务。根据复杂度、依赖、不确定性、验证及中断风险判断，不单凭文件数量或改动大小；开发、排查或重构只要能受益于分阶段规划和验证即可适用，不要求任务规模大，普通问答与小范围独立修改通常直接处理。

先判断，再创建配置或目录。自主启用时简短说明原因即可，不必例行询问是否使用技能；始终遵守用户请求的范围和执行权限。继续未完成的活动目标时沿用流程，即使剩余工作不多，也尊重明确的暂停或禁用要求。无关任务不因存在状态目录就恢复旧目标；不启用时保持工作流状态不变。

旧目标结束后，对每个新的用户任务重新判断；适用时无需用户点名也可启用，不适用则保留原目标文档。替换未完成目标前先确认目标归属，不自动恢复已取消的工作。

### 配置与执行

启用后先读取 `config.yaml`，仅在缺失时创建。配置记录可见性模式，以及 `commit` 下的提交风格和语言，每项都注明当前值、可填值的作用和默认值。用户指定的设置按要求填，其余默认隐私模式、Conventional Commits 和英文提交描述；已有值持续沿用，用户要求时修改。

初始化时在所选模式下创建 `memory.md` 和固定的 `roadmap/`，同时创建两种模式共用的 `private/work/`。目标文档全部放在 `roadmap/` 中，分别记录总览、状态、背景、里程碑计划、计划变更历史和执行历史。初次规划须完整覆盖全部目标。

目标未完成时，技能在相关开发对话中持续使用，恢复当前下一行动，明确暂停或禁用的除外。完成或经用户明确要求取消后，技能停用，文档留在原位；下次因用户明确要求或适用性判断而启用技能开展新的用户目标时，将旧文档内容归档，再在原 `roadmap/` 中创建新文档。`config.yaml`、`memory.md` 和 `private/work/` 持续保留。

每个正常小阶段结束时必须有：

- 已完成的 roadmap 项；
- 项目适用的验证；
- 更新后的 progress 日志；
- 一次 Git commit；
- 明确的下一步。

Commit message 有两种风格可选：

约定式提交（Conventional Commits，默认）：
```text
type(scope): <描述>
```

阶段式提交（Phase-style，可选）：
```text
Phase X.Y: <描述>
```

描述使用 `config.yaml` 中的 `commit.language`，默认 `en`（英文）；提交类型和 Phase 格式前缀保持原有语法。

当一个大阶段完成时，agent 必须先单独执行 milestone review checkpoint 再继续。这个 checkpoint 沿用最后一个规划阶段的编号并添加复核后缀，先确认范围，再精简本大阶段工作，运行最完整且相关的验证，审查回归或集成缺口，debug 并修复范围内的问题，重新验证，记录 progress，并提交这次收尾。

工程护栏是：

- 先思考再写代码；
- 保持方案简单；
- 在已有代码库里做小范围、精确修改；
- 围绕具体目标验证结果。

## 仓库状态文件

**协作模式：**
```text
.checkpoint-karpathy/
  config.yaml
  memory.md
  roadmap/
  private/
    work/
  archive/
```

**隐私模式：**
```text
.checkpoint-karpathy/
  private/
    config.yaml
    memory.md
    roadmap/
    work/
    archive/
```

初始化同时创建 `config.yaml`、`memory.md`、`roadmap/` 和 `private/work/`，已有目录继续使用。`archive/` 及 work 分类子目录按需创建。协作模式提交配置、项目记忆、目标文档和归档；隐私模式将它们放在被 Git 忽略的 `private/` 下。

### 配置

生成的 `config.yaml` 自带逐项说明，用户修改对应的 YAML 值，注释说明配置项：

```yaml
# 规划文档的可见性和位置，默认 privacy。
# collaborative：协作模式，配置、项目记忆、目标文档和归档纳入 Git。
# privacy：隐私模式，放在 Git 忽略的 private/ 下。
mode: privacy

commit:
  # 提交信息格式，默认 conventional。
  # conventional：约定式提交，例如 feat(auth): add login。
  # phase：阶段式提交，例如 Phase 1.1: add login。
  # 修改风格后，同步更新活动计划中尚未完成的提交目标。
  style: conventional

  # 提交描述的语言代码，默认 en（英文）。
  # 例如 zh（中文）、ja（日文）、zh-CN（简体中文）。
  # 与配置注释、项目记忆及路线图记录的语言相互独立。
  # 修改语言后，同步更新活动计划中尚未完成的提交目标。
  language: en
```

提交设置使用分级配置 `commit.style` 和 `commit.language`，不兼容旧版扁平配置；脚本会拒绝旧配置且不改动文件。首次初始化可用 `--commit-message-language zh` 设置提交描述语言，默认 `en`，也接受 `ja`、`zh-CN` 等语言代码。此参数不改变控制配置注释和记忆模板的 `--language en|zh`，也不改变目标输入中控制生成记录文案的 `language`。重复初始化保留已有设置并拒绝冲突覆盖；用户要求更改时编辑 YAML，并更新尚未完成的提交目标。

切换协作／隐私模式时，在目标位置创建或复用 `roadmap/`，先检查冲突，再将活动目标内容迁入该目录、将 `config.yaml` 和 `memory.md` 迁入其上一级状态目录。移动前检查全部目标位置的冲突；若两处都有记忆，先核对合并，不能覆盖任一副本。保留源目录，保全文档内容及内部链接。已有归档、隐私笔记和 work 保留原位。切到隐私模式时，在下次相关提交中移除旧路径的跟踪；已有 Git 历史仍然存在。

### 项目记忆

`memory.md` 跨会话、跨目标保存用户偏好、项目约定和踩坑经验。初始化时按 `--language en|zh` 创建三个空白分类；重复初始化保留已有内容，旧项目仅在缺少文件时补建。

规划或恢复工作前先读取。记录已确认的信息，按需注明适用范围及来源或证据，尚未确认的内容明确标注。踩坑经验记录触发条件、现象及原因、有效办法、需避免的操作和相关环境或版本。内容保持精简，有长期信息变化时才更新，并清理失效约定，不在每次检查点机械追加。当前用户指令和项目规则优先。

当前进度、下一步、目标专属背景及排查历史仍留在六份 roadmap 文档中。创建、完成、取消、归档目标均保留记忆；可见性切换时随配置迁移。协作模式纳入 Git，隐私模式忽略；敏感细节在两种模式下都放在私有笔记中。

### 项目状态脚本

项目状态脚本需要 **Python 3.9+** 和 **PyYAML >= 6.0**。使用前，在运行脚本的 Python 环境中安装依赖：

```bash
python3 -m pip install -r /技能路径/scripts/requirements.txt
```

使用已安装技能中的脚本，并填写实际项目根目录：

```bash
python3 /技能路径/scripts/init_project.py --project /项目路径 --language zh
# 通过标准输入传入完整的结构化 JSON，见下方链接中的调用示例。
python3 /技能路径/scripts/create_goal.py --project /项目路径
python3 /技能路径/scripts/archive_goal.py --project /项目路径 --title old-goal-summary
```

初始化创建带注释的 YAML 配置、项目记忆模板和固定的空目录，并添加 private 的 Git 忽略规则。省略 `--mode` 时，新项目默认隐私模式，已有项目沿用原配置；默认值变化不会迁移已有项目。用户要求协作模式或阶段式提交时，分别传 `--mode collaborative`、`--commit-message-style phase`。已有配置、项目记忆和完整目标文档保持原样，部分缺失的状态先恢复。agent 将结构化 JSON 通过标准输入传给 `create_goal.py`，脚本校验后按模板生成六份实际文档，计划项均未勾选，并在 progress 记录“生成线路图”、在 changelog 记录“建立初始计划”。完整输入格式和调用示例见[结构化目标输入](../references/goal-input.md)。替换已结束目标时，先用 `--check-only` 校验新内容，再归档旧目标，最后用同一份输入创建新文档。归档脚本读取配置，只移动旧目标内容，保留空的固定 roadmap 目录；配置、项目记忆和 work 持续保留。状态字段要求和失败恢复见[脚本说明](../references/project-state.md#helper-commands)。

### 路线图文档

```text
roadmap/
  README.md
  status.md
  context.md
  milestones.md
  changelog.md
  progress.md
```

| 文档 | 内容 |
|---|---|
| README.md | 目标、整体验收、范围、工作类型、初始状态、导航 |
| status.md | 完成状态、当前状态、当前阶段、下一行动 |
| context.md | 约束、假设、风险、阻塞及其证据和状态 |
| milestones.md | 完整里程碑、子阶段、依赖、验收、验证、提交目标、复核及完成状态 |
| changelog.md | 实质性计划变更的原因、内容和影响 |
| progress.md | 实际改动、验证结果、提交、执行决策及问题处理 |

创建这六份文档，内容详略与任务规模相称。详细状态只在一处维护，其他文档通过稳定编号和相对链接引用。最新状态覆盖更新，历史追加；普通勾选和下一行动更新无需写计划变更记录。下一行动也可能是里程碑复核或解除阻塞。

恢复任务时先读项目级 `memory.md`，再读 `README.md`、`status.md`、最近进度和当前里程碑，再按需读取相关背景及依赖。需要了解决策原因时读取计划变更历史；变更范围、跨里程碑依赖或进行最终验收时核对完整计划。普通检查点同步更新里程碑勾选、状态和进度，其他文档在对应信息变化时更新。

文档模板见 [roadmap-templates.md](../references/roadmap-templates.md)。文档较长时可继续按里程碑或查阅需要拆分，保持完整规划和导航。正式设计文档留在项目文档位置，由路线图引用。

### 完成状态与归档

完成状态记录在 `roadmap/status.md`：

- `incomplete`（未完成）：目标有效，继续当前任务；进行中、暂停、受阻写入当前状态。
- `completed`（已完成）：所有阶段、里程碑复核、提交和整体验收均完成，有验证记录。
- `cancelled`（已取消）：用户明确要求或确认终止；记录原因及终止经过，未完成项保留原状。

已完成和已取消采用相同归档流程：下次因用户明确要求或适用性判断而启用技能开展新的用户目标时，将 `roadmap/` 内全部内容直接移入 `archive/YYYYMMDDa-<旧目标概括>/`，含额外文件和子目录。日期后字母递增，避免冲突。新任务不启用工作流时，旧目标文档保持原位。

固定 `roadmap/` 目录保留，再在其中创建新目标文档。`config.yaml` 和 `memory.md` 持续保留并复用。

## 临时工作文件

两种模式都在初始化时创建 `.checkpoint-karpathy/private/work/`，由 `.checkpoint-karpathy/private/` 的 gitignore 规则覆盖。切换模式和归档目标时保持原位；不自动归档，也不在新任务开始时自动清空。

根目录不平铺文件。按用途或任务分类，按需创建 `logs/`、`verification/`、`tools/`、`reports/`、`browser/`、`screenshots/`、`configs/`、`fixtures/`、`backups/`、`drafts/`、`bin/`、`artifacts/` 等目录，再按任务或批次细分。

临时内容单独按需保留或清理，遵循项目删除规则。长期结论与验证摘要写入 `roadmap/progress.md`，使归档文档不依赖临时文件也能说明结果。需保留的原始证据可按任务放在 work 中并记录路径；正式源码、长期维护的测试和交付物留在各自项目位置。

## 技能文件组织

[SKILL.md](../SKILL.md) 保留执行流程、强制约束，并在需要细节的操作处提供链接。开始对应操作前，读取相关引用文档：

- [项目状态](../references/project-state.md)：配置、初始化、可见性模式切换和归档。
- [结构化目标输入](../references/goal-input.md)：字段、校验规则和 JSON 调用示例。
- [路线图模板](../references/roadmap-templates.md)：文档职责和目标模板。
- [检查点细节](../references/checkpoint-details.md)：进度模板、里程碑复核和验证方法查找。

## Gitignore

在 `.gitignore` 中加一行：

```gitignore
.checkpoint-karpathy/private/
```

隐私模式下配置、项目记忆、`roadmap/` 和归档都在 `private/` 内。两种模式的 work、备份和敏感笔记均由同一规则覆盖。

不要直接忽略整个 `.checkpoint-karpathy/`，除非你有意隐藏全部工作流状态。
