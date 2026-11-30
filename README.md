# 高校学位论文 Word 排版技能

`university-thesis-format` 是一个 Codex 技能，用于按模块检查和小修研究生学位论文。可只处理某章、某张表或某类题注。排版优先使用 Word 原生样式、多级编号、题注、交叉引用和目录字段，方便后续在 Word 中继续编辑。

## 安装

在终端克隆仓库，并把技能目录复制到 Codex 的个人技能目录。

```sh
git clone https://github.com/zhuzhuyumeng/china-graduatepaper-skill.git
cd china-graduatepaper-skill
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
cp -R university-thesis-format "$skills_dir/"
```

## 使用

在 Codex 中附上要检查或修改的 Word 文档。需要按特定学校或院系要求排版时，一并附上格式规范。然后调用技能并指出要处理的范围。

```text
$university-thesis-format 只修第二章的标题和多级自动编号
$university-thesis-format 只给第三章的图添加 Word 自动题注
$university-thesis-format 只修表 3.2 的跨页，续页自动重复表头
$university-thesis-format 只更新目录页码
```

## 模块

| 模块 | 可处理的内容 |
|---|---|
| [前置页](university-thesis-format/references/front-matter.md) | 中文封面、英文封二、书脊、声明、中英文摘要和关键词 |
| [正文与标题](university-thesis-format/references/body-headings.md) | 正文样式、标题层级、多级自动编号、标题跨页 |
| [图表与公式](university-thesis-format/references/captions-equations.md) | 表格自动编号、自动图注、长表跨页、重复表头、公式编号和交叉引用 |
| [目录与页码](university-thesis-format/references/contents-pagination.md) | 自动目录、局部刷新、页码格式和分节 |
| [参考文献与法学注释](university-thesis-format/references/references-notes.md) | 文献著录样例、法学注释、编号与正文引用核对 |

用户指定制作可复用的 Word 模板时，可调用[模板复用](university-thesis-format/references/word-template.md)，将指定模块的样式、列表和字段保存为 `.dotx`，并用新建副本验收。

技能以用户提供的校级或院系规范为准。样例中的「XX大学」、英文校名及学校代码均为占位信息。
