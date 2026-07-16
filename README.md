# 临时抱佛脚与教材提炼

这个仓库包含两个相互配合、也可以独立使用的中文 AI Skill：

- `教材提炼`：把扫描版或文字版 PDF 教材按页分批读取，压缩为供后续 AI 使用的按章按节 Markdown 知识骨架，并维护公式表、符号表、关键图、覆盖清单和疑点记录。
- `临时抱佛脚`：先确认课程目录，再根据老师 PPT、教材提炼资料、原教材、往年题、作业和考试范围，自行补齐必要教学逻辑，逐章生成考试地图、讲知识点、带例题、出练习和批改。

两个内部 Skill 名称分别是 `jiaocai-tilian` 和 `linshi-baofuojiao`。

## 适合什么场景

- 距离考试时间很短，需要以通过考试和拿步骤分为目标。
- 课程有目录、PPT、教材扫描页、作业、复习题或往年题。
- 手里只有扫描 PDF，希望先转成精炼、可追溯、上下文连贯的章节资料。
- 需要中文讲解，尤其是电气、信号、电路、自动控制、高数、物理等公式和题型密集课程。
- 希望按章节开多个对话学习，同时保留新对话接续摘要。
- 需要维护 `FORMULAS.md` 和 `SYMBOLS.md`，避免公式符号在长对话里混乱。

## 核心能力

- **目录确认先行**：没有确认目录，不生成完整课程计划。
- **资料优先级清晰**：老师范围和真题优先，其次 PPT、教材，最后才是目录和常见考法。
- **扫描教材视觉优先**：处理公式、上下标、图、表、电路图、波形图时，不把 OCR 当作唯一依据。
- **分批与断点续做**：根据页面复杂度每次处理若干页，持续记录页码覆盖、当前小节和下一批范围。
- **不是全文 OCR 或逐段改写**：保留全部独有知识点和逻辑关系，删去教材式引入、重复解释、修辞过渡和冗长例题过程。
- **AI 高密度输出**：默认按定义、前提、结论、公式、最短推导链、方法和图表信息组织，不为行文流畅扩写长段落。
- **教学时自动补全**：`临时抱佛脚` 把知识骨架还原成用户能听懂的教学顺序，不要求提炼文件本身像教材一样面面俱到地讲解。
- **动态调整计划**：用户可以随时追加真题、删减章节、切换学习模式、压缩练习。
- **应试教学**：强调题型识别、固定步骤、公式条件、易错点、部分分写法。
- **章节交接**：每章结束生成新对话接续摘要，减少上下文过长带来的混乱。

## 仓库结构

```text
README.md
jiaocai-tilian/
  SKILL.md
  agents/
    openai.yaml
  references/
    book-workspace.md
linshi-baofuojiao/
  SKILL.md
  agents/
    openai.yaml
  references/
    course-workspace.md
```

`jiaocai-tilian/` 和 `linshi-baofuojiao/` 是真正的 Skill 目录。仓库根目录的 `README.md` 是给人看的说明文档。

## 安装到 Codex

### 方法一：让 Codex 安装

在 Codex 里直接说：

```text
请安装下面两个 Skill：
https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/jiaocai-tilian
https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/linshi-baofuojiao
```

如果仓库是私有仓库，Codex 当前环境需要有访问这个 GitHub 仓库的权限。

### 方法二：使用 Codex skill-installer 脚本

Windows 示例：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" --url "https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/jiaocai-tilian"
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" --url "https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/linshi-baofuojiao"
```

macOS / Linux 示例：

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --url "https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/jiaocai-tilian"
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --url "https://github.com/hmtdpetn/linshi-baofuojiao/tree/main/linshi-baofuojiao"
```

安装后重启 Codex。

### 方法三：手动安装

把仓库里的 `jiaocai-tilian/` 和 `linshi-baofuojiao/` 文件夹复制到 Codex 的个人 Skills 目录：

Windows:

```text
%USERPROFILE%\.codex\skills\linshi-baofuojiao
%USERPROFILE%\.codex\skills\jiaocai-tilian
```

macOS / Linux:

```text
~/.codex/skills/linshi-baofuojiao
~/.codex/skills/jiaocai-tilian
```

然后重启 Codex。

## 安装到 Claude / Claude Code

这个 Skill 使用通用的 `SKILL.md` 结构，核心内容也可以给 Claude 使用。

### Claude 网页版 / 桌面版

如果你的 Claude 账号支持 Skills：

1. 下载本仓库。
2. 将要使用的 `jiaocai-tilian/` 或 `linshi-baofuojiao/` 文件夹分别压缩成 zip。
3. 在 Claude 的 Skills 管理界面上传这个 zip。
4. 启用后，在对话里说明要使用“教材提炼”处理 PDF，或使用“临时抱佛脚”进行复习。

### Claude Code

Claude Code 不同版本对 Skills / Plugins 的入口可能不同。优先使用你当前版本官方支持的 Skill 或 Plugin 导入方式，分别导入本仓库中的两个 Skill 文件夹。

如果当前 Claude Code 没有直接导入 Skills 的入口，可以先用退路方案：

1. 打开要使用的 Skill 的 `SKILL.md`。
2. 将其中的规则放入当前项目的 `CLAUDE.md` 或 Claude Code 的项目级指令中。
3. 将对应的 `references/` 文件作为附加参考保留在项目里。

这种退路不是完整 Skill 安装，但可以让 Claude Code 按相同的复习流程工作。

## 使用示例

先提炼扫描教材：

```text
使用 $jiaocai-tilian。请读取这本扫描版《电路原理》，先识别目录并让我确认，然后从第 1 章开始按小节分批生成 Markdown 资料。
```

只处理指定范围：

```text
使用 $jiaocai-tilian。只提炼第 3 章 3.2 到 3.5 节，每批 3 页，公式和关键图必须保留，并维护全书符号表。
```

第一次建课：

```text
使用 $linshi-baofuojiao。我要复习《电路原理》，考试还有三天。我先上传目录，请你识别后整理成结构化目录，并让我确认。
```

目录确认后：

```text
目录确认无误。请根据这个目录生成三天复习计划，优先大题、公式、题型识别和步骤分。
```

用提炼资料开始某一章：

```text
开始第 2 章。我没有 PPT，请优先读取教材提炼工作区中本章的 CHAPTER.md、相关小节、公式表和符号表。
```

时间不够时切换节奏：

```text
后面切换到极速过知识点模式，先不穿插练习，练习放到最后总复习。
```

追加真题：

```text
我上传了往年题，请你先识别题型，映射到章节，然后调整后续学习重点。
```

章节结束：

```text
第 3 章结束，请整理公式表、符号表、题型模板、易错点，并生成新对话接续摘要。
```

## 使用建议

- 先给目录，目录必须经过用户确认。
- 每章开始优先上传 PPT；没有 PPT 时优先使用已经提炼的章节 Markdown，没有提炼资料再读教材扫描页。
- 扫描教材较长时，先用 `$jiaocai-tilian` 生成轻量章节资料，原 PDF 只用于核对疑点。
- 真题、作业、复习题可以随时追加，它们会改变重点优先级。
- 如果上下文太长，每章结束后新开对话，并复制 Skill 生成的接续摘要。
- 如果要给别人使用私有仓库，请给对方仓库权限；如果想公开分享，请把仓库改为 Public。

## 注意

这些 Skills 提供教材预处理、复习流程和教学策略，不能替代老师要求、考试通知或教材原文。遇到 PPT、教材、真题不一致时，应以老师明确要求和课程实际考试范围为准。
