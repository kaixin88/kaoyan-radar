# 考研资料搜索 · kaoyan-radar

一个 **Agent Skill**：把「帮我找 2027 考研英语二的真题，要带解析的」变成能直接点开、且说得出是哪一版的那几条。

<p>
<img src="assets/logo-512.png" width="120" alt="icon">
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Skill](https://img.shields.io/badge/SKILL.md-Agent%20Skills-1C4CE2.svg)](https://agentskills.io)

## 和"网盘搜索"有什么不同

网盘搜索找的是"某份内容的某一版"（4K 还是 1080p）；这个找的是**某个备考坐标下的某一份文件**——
`科目 · 年份 · 形态 · 老师 · 完整度`。坐标错一格，给到的就是废纸：上一届的、没解析的、只有讲义没有真题的。

## 特性

- **五维拆解**：科目（含 408 / 333 / 396 / 199 / 306 等代码）、年份（2027 当届 vs 26 上一届）、形态（真题 / 资料包 / 讲义 / 电子书 / 模板）、老师、完整度
- **形态重排**：考研资料"名称人人相同、差别全在后面"，默认按标题排会把"讲义"排在"真题"前面；这里按形态重排（见 SKILL.md §四）
- **优选推荐**：不是打分、不算频次，而是四步规划——定品类地形 → 定"更好"的判据 → 按档规划几路查 → 搜完对照，再告诉你另一条好在哪
- **打印体检**：页数、纸型（A4/A3/A2/8K）、文字版还是扫描件、缩到 A4 损失多少、要几张纸、答案在哪一册
- **去水印**：贴边的页脚水印直接裁（只改页面框、字节数不变、xref 不失效）；跨页重复的文字水印能定位；压正文的图片水印照实说做不了
- **零依赖**：纯 Python 标准库，不装包、不要 API Key

## 安装

支持所有读取 `SKILL.md` 的 agent（Claude Code / Codex / Cursor / Gemini CLI / Trae / WorkBuddy / Copilot …）。

| 客户端 | 放置位置 |
|---|---|
| Claude Code / Codex / Cursor / Gemini CLI | `~/.claude/skills/kaoyan-radar/` 一类（按客户端约定） |
| WorkBuddy | `~/.workbuddy/skills/kaoyan-radar/` |
| 其他 | 放进任意技能目录，保证 `SKILL.md` 在根层 |

脚本零依赖，`python3` 即可。首次使用不需要登录任何账号。

## 用法

对着 agent 说一句就行：

- "帮我找 2027 考研英语二的历年真题，要带解析的"
- "政治的押题卷有吗，肖四那种，最新的"
- "333 教育综合的笔记有吗，要能打印的"
- "这份专业课资料打出来几页？缩到 A4 会不会看不清"

## 目录

```
SKILL.md                 判断层：什么时候用、怎么拆、怎么筛、怎么输出
references/keywords.md   词表：年份写法、科目代码、老师/资料名、形态词、必剔杂项
references/prefer-signals.md  优选的四步规划法，以及"绝不能做什么"
scripts/radar.py         采集与判断分离的检索器（多源、去重、验链、JSON）
scripts/print_prep.py    打印前体检 + 水印检测/裁边（只读，零依赖）
```

## 能力边界（照实说）

- 只检索公开分享的索引，不做付费课程的破解、代下、倒卖
- 网课视频单独条目很少，多数只有配套讲义；"考研 网课"这类查询会明说少
- 单查询去重后常常只有 3–8 条，靠多路并行凑；凑不满就直说"就这几条"
- UC / 115 / 迅雷的链接判不了存活，标"未验"而不是说成失效

## License

MIT
