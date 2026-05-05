---
name: arxiv-paper-monitor
description: 在 arXiv 上检索指定主题的最新论文，自动下载全文并生成简洁的学术快报（一句话概括+做了什么+发现了什么+为什么值得关注）。支持多主题并行检索、按时间筛选、自动去重。适合快速追踪学术动态和公众号学术分享。当用户提及"检索arXiv论文""最新MRAM论文""TMR传感器文献""下载论文""整理文献""arXiv搜索"及类似变体时触发。
---

# arXiv 论文检索与学术快报

## 概述

从 arXiv 检索指定主题的最新论文，下载全文阅读后生成**简洁的学术快报**——目的是快速了解领域动态和新兴方法，也适合在公众号上做学术分享。输出一个 Markdown 文件，干净利落。

## 目录结构

所有输出放在 `papers/` 下：

```
papers/
├── .dedup.json                     # 全局去重（跨所有分类）
├── YYYY-MM-DD_{topic-slug}.md       # 单次检索报告
├── pdfs/                           # PDF 按稳定分类存放（永久保留）
│   ├── 磁传感器/
│   │   └── 2605.00491_Tagami_Spin-Flip-Transition.pdf
│   ├── 磁性材料/
│   │   └── 2605.02065_Chandra_Multiscale-Cobalt-Ferrite.pdf
│   ├── 磁存储器/
│   ├── MTJ与自旋输运/
│   ├── 拓扑输运/
│   ├── 新兴自旋电子学/
│   └── 其他磁输运/
└── cache/                          # 临时下载（报告生成后自动删除）
```

**PDF 存放规则**：论文分类确定后，PDF 移至对应的分类子目录。分类间不重复存放。这样按分类浏览即可找到所有论文，不受检索关键词影响。

## 论文分类方案

无论用户用什么关键词检索，所有论文按以下**稳定分类**归档。分类基于论文的实际内容（标题+摘要+全文），而非检索词：

| 分类 | 英文 | 覆盖范围 |
|------|------|---------|
| **磁存储器** | MRAM | STT/SOT/toggle MRAM、存储单元与阵列、耐久性、写入/读取方案、eMRAM |
| **磁传感器** | Magnetic Sensors | TMR/GMR/AMR 传感器、电流/角度/位置检测、MTJ 基探测器、生物磁传感 |
| **MTJ 与自旋输运** | MTJ & Spin Transport | 磁隧道结物理、自旋转移矩、自旋泵浦、自旋霍尔效应、DMI、自旋轨道耦合 |
| **磁性材料** | Magnetic Materials | 铁磁/反铁磁/交替磁体（altermagnet）、二维磁体、Heusler 合金、亚铁磁、斯格明子（skyrmion） |
| **拓扑输运** | Topological Transport | 外尔/狄拉克半金属、拓扑绝缘体、手性反常、量子振荡、量子反常霍尔效应 |
| **新兴自旋电子学** | Emerging Spintronics | 自旋逻辑、神经形态计算、自旋振荡器、磁振子学（magnonics）、概率计算 |
| **其他磁输运** | Other Magnetotransport | AMR、CMR、不属以上分类的磁电阻现象 |

分类时注意：
- 一篇论文可能跨类，归入**最核心贡献所在**的分类
- 如果确实跨两个分类，在报告中标注「→ 也涉及 {另一分类}」
- 报告内论文按分类分组，同一分类内按提交日期倒序

## 第一步：确定检索范围

用户可以直接指定关键词和时间：
- 「检索最近一周的 MRAM 论文」
- 「看看 TMR sensor 最近两周有什么新文献」
- 「搜索 arXiv 上 spintronics + skyrmion 最近一个月的论文」

也可以从 `config.json` / `config.example.json` 读取预设的 topics 和 time_range。用户的即时指定优先于 config。

## 第二步：WebSearch 多轮搜索（主要发现渠道）

**WebSearch 是主要发现手段**——arXiv API 的关键词匹配过于机械，且频繁限流。WebSearch 的语义理解能力能跨关键词发现相关论文。

对每个 topic/关键词，执行 **2-3 轮 WebSearch**，每轮用不同措辞：

**第一轮（精确匹配）**：
```
site:arxiv.org "TMR sensor" OR "tunnel magnetoresistance" 2026
```

**第二轮（扩展语义）**：
```
arxiv.org magnetic tunnel junction sensor magnetoresistive recent
```

**第三轮（arXiv ID 范围扫描，可选）**：
```
arxiv.org 2605.0 cond-mat spintronics magnetism
```

通过 arXiv ID 前缀（如 `2605` = 2026年5月）缩小时间范围。

## 第三步：arXiv API 提取元数据（辅助验证）

对 WebSearch 发现的每篇论文，通过 arXiv API 获取精确的结构化元数据：

```
curl -L -s "https://export.arxiv.org/api/query?id_list={arxiv_id1},{arxiv_id2},..." -o papers/cache/meta_{topic}.xml
```

单次可传多个 ID（逗号分隔，最多 30 个）。从 XML 提取：
- `<title>` — 精确标题
- `<name>` — 完整作者列表（取第一作者姓 + 最后作者名作为通讯作者）
- `<published>` — 精确提交日期
- `<summary>` — 摘要
- `<arxiv:comment>` — 页数/图表数

**限速**：每次 API 请求间隔 ≥ 10 秒。遇 `Rate exceeded` 等 60 秒。

## 第四步：去重 + 时间筛选

1. **读取 `papers/.dedup.json`**
2. 对每条候选论文：arXiv ID 已在去重文件中 → 跳过；`<published>` 日期不在窗口内 → 跳过
3. 超 `max_papers_per_topic` 时优先保留最新的

去重文件格式：
```json
{
  "seen": {
    "2605.02295": {"date": "2026-05-05", "category": "其他磁输运"},
    "2605.00491": {"date": "2026-05-05", "category": "MTJ 与自旋输运"}
  },
  "last_updated": "2026-05-05"
}
```

## 第五步：获取全文

对每篇通过筛选的论文，按优先级：

**A. HTML 全文（首选）**
```
curl -L -s "https://arxiv.org/html/{arxiv_id}v1" -o papers/cache/{arxiv_id}.html
```
Read 工具直接读取 HTML，文字和公式均可正常提取。

**B. PDF 下载 + 重命名（永久保留）**

无论 A 是否成功，**都下载 PDF**——HTML 用于阅读，PDF 用于存档。

```
curl -L -s "https://arxiv.org/pdf/{arxiv_id}" -o papers/cache/{arxiv_id}.pdf
```

阅读完毕后，将 PDF 重命名为**可读文件名**并移至 `papers/pdfs/`：

**命名规则**：`{arXivID}_{第一作者姓}_{3-5个核心词}.pdf`
- 示例：`2605.02295_LekawaRaus_Quantum-Limits-Electronic-Transport.pdf`
- 示例：`2605.00491_Tagami_Spin-Flip-Transition-Metal-NCTO.pdf`

**生成方法**：
1. 取论文标题的前 5-7 个实词（去掉 a/an/the/of/in/for/with/and/on 等虚词）
2. 每个词首字母大写，用 `-` 连接
3. 总长度控制在 80 字符以内
4. 第一作者姓：取 `<name>` 标签中第一个作者的姓（最后一个单词）

```
mv papers/cache/{arxiv_id}.pdf "papers/pdfs/{分类}/{arxiv_id}_{FirstAuthorSurname}_{ShortTitle}.pdf"
```

其中 `{分类}` 是论文被归入的稳定分类名（如 `磁性材料`、`磁传感器`）。
保留 arXiv ID 作为前缀的好处：文件名全局唯一，可以直接映射回 arXiv 页面。

**C. 摘要页（A 和 B 均失败时）**
```
curl -L -s "https://arxiv.org/abs/{arxiv_id}" -o papers/cache/{arxiv_id}.html
```
从 HTML meta 标签提取标题、作者、摘要。报告中标注「基于摘要」。

## 第六步：生成学术快报

每篇论文用 **5 行以内**的紧凑格式总结，不写长篇：

```markdown
### 论文标题（保留英文原文）

**通讯作者**：Corresponding Author (Affiliation)
**arXiv**：[ID](https://arxiv.org/abs/ID) · 提交：YYYY/MM/DD

**核心贡献**：（用一句话说清楚这篇论文的核心贡献）

**方法**：（2-3 句：用什么方法/实验/理论，解决了什么问题）

**关键结果**：（2-3 句：核心数据、性能指标、与已有方案的对比结论）

**创新与启示**：（1-2 句：创新性何在、对本领域有何启发、是否可能开启新方向）
```

**作者提取规则**：
- **只列通讯作者**（通常为最后一位作者），后括号标注所属单位
- 从 PDF/HTML 的 affiliation 字段提取单位信息
- 如果论文未明确标注通讯作者，默认取最后一位作者

**写作要求**：
- 中文撰写，专业术语首次出现时保留英文原文（如「垂直磁各向异性（PMA）」）
- 客观、不吹不黑；仿真结果和实验结论要区分
- 不写「本文」「作者」等论文腔——直接陈述
- 指标和数据必须准确，不确定的标注「据摘要」「待核实」

## 第七步：组装报告

保存到 `papers/YYYY-MM-DD_{topic-slug}.md`：
- `topic-slug` 由用户指定的检索关键词精简而来（如 `TMR-sensor`、`MRAM-STT`、`spintronics-skyrmion`）
- 同一天不同 topic 各自独立文件，不会互相覆盖
- 同一天同一 topic 再次检索时，追加到已有文件的对应分类 section（标注「📎 补充检索」）

```markdown
# 📄 arXiv 学术快报 — YYYY/MM/DD

> 📅 检索日期：YYYY/MM/DD · ⏰ 最近 N 天
> 🔍 检索范围：{用户指定的关键词}
> 📊 检索 N 篇 · 去重后 M 篇 · 全文 K 篇 / 摘要 L 篇

## 本期速览

（2-4 句话：用户查的这几个方向有什么新动向？存在交叉主题吗？）

## 磁存储器

（该分类下的论文，按日期倒序）

---

## 磁传感器

（该分类下的论文）

---

## MTJ 与自旋输运

...
```

**没有论文的分类不出现。** 如果某次检索只有 2 个分类有论文，报告只包含这两个分类的 section。

如果同一日期已有报告，将新论文按分类追加到已有报告的对应 section，并在文件头部标注「📎 补充检索」。

每篇论文的摘要格式见第五步。

## 第八步：推送到飞书

将学术快报推送到飞书群，Webhook URL 为：

```
https://open.feishu.cn/open-apis/bot/v2/hook/1210be6f-d5fa-440e-9883-efcae834a123
```

推送 **2 条消息**：

**消息 1 — 总览卡片（交互式卡片）**

写入临时文件 `tmp_feishu_arxiv.json`，内容：

```json
{"msg_type":"interactive","card":{"header":{"title":{"tag":"plain_text","content":"📄 arXiv 学术快报 | YYYY/MM/DD"},"template":"turquoise"},"elements":[{"tag":"markdown","content":"🔍 检索范围：{关键词}\n⏰ 最近 N 天 · 📊 收录 M 篇\n\n**本期分类分布：**\n🧲 磁传感器：N 篇\n🔬 MTJ 与自旋输运：N 篇\n（列出有论文的分类及数量）\n\n📎 详细快报见下一条消息"},{"tag":"hr"},{"tag":"note","elements":[{"tag":"plain_text","content":"由 Claude 自动生成 · 基于 arXiv 公开论文"}]}]}}
```

**消息 2 — 论文快报文本**

写入临时文件，内容为每条论文的一句话概括 + arXiv 链接。每条一行，按分类分组：

```
🧲 磁传感器
• 在反铁磁/NCTO异质结中通过纵向MR实现自旋翻转电学检测
  → https://arxiv.org/abs/2605.00491

🔬 MTJ 与自旋输运
• 交替磁体KV₂Se₂O基MTJ预测巨TMR > 7.57×10⁷%
  → https://arxiv.org/abs/2604.14776
```

发送后删除临时文件。

⚠️ **编码关键**：Windows 下必须先用 Write 工具写 JSON 到临时文件，再 `curl -d @文件路径` + `charset=utf-8` 发送。

## 第九步：更新去重并清理

1. 将本期处理的所有 arXiv ID 追加到 `papers/.dedup.json`
2. 更新 `last_updated`
3. **删除 `papers/cache/` 下所有文件并移除目录**（PDF 已移至 `papers/pdfs/` 保留）

## 使用示例

```
检索最近一周 MRAM 和 STT-MRAM 的论文
查 arXiv 上 TMR sensor 近两周的文献
最近一个月 spintronics 有什么新论文
读一下 arXiv 2604.22574
```

## 注意事项

- **WebSearch 优先于 API**：用多轮不同措辞的 WebSearch 发现论文，API 仅用于精确提取元数据
- API 必须 HTTPS，每次请求间隔 ≥ 10 秒，遇限流等 60 秒
- HTML 全文优先于 PDF——Read 工具对 HTML 的文字提取远优于图文混合 PDF
- 去重以 arXiv ID 为准
