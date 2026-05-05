# arXiv Paper Monitor

一个 arXiv 论文检索与学术快报生成器——Claude Code 技能（Skill）。

配置你关注的学术领域，Claude 自动检索 arXiv 最新论文，下载全文阅读后生成简洁的学术快报，推送到飞书群，PDF 按学科分类永久存档。

## 特性

- **智能搜索**：WebSearch 多轮语义搜索 + arXiv API 精确元数据提取，比单一 API 检索覆盖论文多 3-4 倍
- **自动去重**：全局去重索引，同一篇论文不会重复下载和处理
- **结构化快报**：每篇论文提炼为「核心贡献 + 方法 + 关键结果 + 创新与启示」
- **稳定分类**：7 个固定学科分类，不受检索关键词变化影响
- **PDF 归档**：自动下载 PDF，按学科分类存放，文件名可读（arXiv ID + 第一作者 + 关键词）
- **飞书推送**：交互式卡片总览 + 论文清单，自动推送到飞书群
- **多主题支持**：可预设多个检索主题，也支持即时指定关键词和时间范围

## 快速开始

### 1. 安装

```bash
cd your-project
mkdir -p .claude/skills
git clone https://github.com/RobinSpin77/arxiv-paper-monitor.git .claude/skills/arxiv-paper-monitor
```

### 2. 配置（可选）

```bash
cp .claude/skills/arxiv-paper-monitor/config.example.json .claude/skills/arxiv-paper-monitor/config.json
```

编辑 `config.json` 填入你关注的领域。也可以不配置，直接在对话中指定关键词。

### 3. 使用

```
检索最近一周的 MRAM 论文
查 arXiv 上 TMR sensor 近两周的文献
最近一个月 spintronics 有什么新论文
读一下 arXiv 2605.02295 这篇
```

## 输出结构

```
papers/
├── .dedup.json                           # 全局去重
├── 2026-05-05_TMR-sensor.md              # 检索报告（按日期+关键词命名，互不覆盖）
├── 2026-05-05_spintronics.md
└── pdfs/                                 # PDF 按学科分类永久存档
    ├── 磁传感器/
    ├── 磁存储器/
    ├── MTJ与自旋输运/
    ├── 磁性材料/
    ├── 拓扑输运/
    ├── 新兴自旋电子学/
    └── 其他磁输运/
```

## 论文分类方案（7 类，稳定不变）

| 分类 | 覆盖范围 |
|------|---------|
| **磁存储器** | STT/SOT/toggle MRAM、存储单元与阵列、eMRAM |
| **磁传感器** | TMR/GMR/AMR 传感器、电流/角度/位置检测、生物磁传感 |
| **MTJ 与自旋输运** | 磁隧道结物理、自旋转移矩、自旋霍尔效应、DMI |
| **磁性材料** | 铁磁/反铁磁/交替磁体、二维磁体、Heusler 合金、斯格明子 |
| **拓扑输运** | 外尔/狄拉克半金属、拓扑绝缘体、手性反常 |
| **新兴自旋电子学** | 自旋逻辑、神经形态计算、自旋振荡器、磁振子学 |
| **其他磁输运** | AMR、CMR、未归类磁电阻现象 |

分类基于论文**实际内容**（标题+摘要+全文），而非检索关键词。无论你用 `MRAM`、`spintronics` 还是 `skyrmion` 搜索，同一篇论文始终归入同一分类。

## 配置说明

`config.json`（从 `config.example.json` 复制）：

```json
{
  "topics": [
    {
      "name": "TMR磁传感器",
      "keywords": ["TMR sensor", "tunnel magnetoresistance", ...],
      "arxiv_categories": ["cond-mat.mes-hall", "physics.app-ph"]
    }
  ],
  "time_range": "last_7_days",
  "max_papers_per_topic": 15,
  "output_dir": "papers"
}
```

## 飞书推送

如需飞书推送，将你的 Webhook URL 告知 Claude：「帮我配置飞书机器人，Webhook 地址是 xxx」。技能会自动将学术快报推送到群聊。

## 依赖

- Claude Code（提供 WebSearch、WebFetch、Bash、Write 等工具）
- 飞书机器人 Webhook（可选，仅用于推送）
- 无需额外安装任何包

## 许可

MIT
