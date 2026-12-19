# Evidence-First Decision Audit（强证据反迎合决策审计协议）

[English](README.md) | [简体中文](README_zh.md)

一套跨平台通用的「反迎合、防抬杠、重实证、给止损」AI Agent Skill，专为职业转型、创业、副业、赛道押注等重大决策设计。

大多数 AI 助手默认开启礼貌迎合模式（「好想法！只要坚持就能成功！」）；一旦你要求它「犀利一点」，又容易矫枉过正变成为了杠而杠。**Evidence-First Decision Audit** 通过结构化审计协议，强迫 AI 分级核查外部硬证据、先钢人再打致命承重假设、做 12 个月事前验尸，并直接压出本周最便宜的外部验证动作与止损线。

## 为什么比直接让 AI「说实话」好用？

| 普通 AI 的常见翻车点 | 本技能的解决机制 |
| :--- | :--- |
| 心理按摩、鸡汤鼓励、把缺点包装成高级词 | 先复述真实底牌与约束，每夸一条优势必须并排写清代价面 |
| 拿社媒爆款帖或大拿暴论当决策依据 | 强制三级证据分级（一级法规/大样本数据 > 二级市场/JD 现实 > 三级社媒观点） |
| 一口气列 15 条泛泛而谈的风险，看完记不住 | 先钢人论证再反驳，反对意见严格封顶 **3 条承重假设** |
| 你反驳一句就滑跪附和，或拿到新证据仍嘴硬抬杠 | 内置**多轮对抗守则**：无新事实不滑跪，有新证据立刻坦承修正 |
| 把反复分析、优化框架当成行动（元拖延） | 自动切换深浅模式、限制挑刺最多 2–3 轮，强制压出 48 小时到 1 周内的小批量验证 + 止损线 |

## 效果对比示例

**提问**：「我想辞职花半年全职做 AI 自媒体 + 独立开发，别安慰我，直接说这事靠不靠谱。」

- **普通 AI**：「很有勇气的决定！AI 是大趋势，建议你先确定细分定位，保持日更，同时留好半年生活费……」
- **挂载本技能后**：
  1. **开头直接给总判断**：指出同时零基础冷启动「内容流量 + 软件产品」的双线失血陷阱，拆分可行的主线与应降级的副线。
  2. **分级取证**：核查真实中位数变现率、停更率与个人现金流/机会成本，而不是引用头部幸存者案例。
  3. **只抓 Top 3 承重假设**：按 `失败后果 × 出错概率 × 验证便宜度` 排序，每条写成 `若 ___ 不成立则方案失效`。
  4. **12 个月事前验尸**：直接点出一年后最可能致死的 1 个原因，以及前 90 天会露出的预警信号。
  5. **最低成本测试 + 止损线**：例如辞职前先用业余时间跑完 5–10 次真实付费预售或用户访谈，并写死触发止损的量化指标。

## 仓库结构

```text
evidence-first-decision-audit/
├── SKILL.md        # 英文主版（支持自动跟随用户提问语言回复）
├── SKILL_zh.md     # 原生简体中文版
├── README.md       # 英文说明文档
├── README_zh.md    # 中文说明文档
└── LICENSE         # MIT 开源协议
```

## 安装与使用

兼容所有支持 `SKILL.md` 或自定义指令的 AI 工具与 Agent 框架。

### Claude Code / Codex / Agent Skills 标准客户端
将整个文件夹放入你的技能目录（如 `.claude/skills/evidence-first-decision-audit/` 或 `~/.claude/skills/evidence-first-decision-audit/`），客户端会自动识别 `SKILL.md`。

### Gemini / ChatGPT / Cursor / 其他 AI 客户端
- **支持自定义技能的客户端**：直接导入 `SKILL_zh.md`（纯中文场景）或 `SKILL.md`（通用双语场景）。
- **Cursor**：将 `SKILL.md` 或 `SKILL_zh.md` 正文放入 `.cursor/rules/evidence-first-decision-audit.mdc`。
- **网页版 AI**：粘贴进 Custom Instructions、Gem / Project 系统指令框，或直接贴在决策对话的第一轮。

## 触发示例

- 「别安慰我，用证据审计一下我转行做 [方向 A] 还是 [方向 B]，我的真实底牌是……」
- 「帮我对 [某个副业/创业想法] 做一次深度决策审计和 12 个月事前验尸，写出止损线。」
- 「快速模式：帮我对比 Offer A 和 Offer B，这是具体薪资和约束条件……」

## 谱系与诚实声明

本技能站在 Gary Klein 1989 年的事前验尸法（Kahneman 推广）、钢人论证传统与 SycEval（Fanous et al.，斯坦福，2025 年 2 月，https://arxiv.org/abs/2502.08177）之上：该研究在数学与医疗数据集上测得，有害的退行性迎合（原答案正确却顺着用户改错）占 14.66%，且迎合一旦触发，多轮持续率达 78.5%。失败模式三分类标签源自 Shreyas Doshi 的风险分类框架，经 directiveforge 的 pre-mortem 技能借鉴，未来头条式失败叙事与审计留档借鉴自 andrea-thaena/founder-skills；机制借鉴、文字重写。另：承重假设排序、证伪格式与禁止造怀疑借鉴自 [phuryn/pm-skills（`strategy-red-team`）](https://github.com/phuryn/pm-skills/blob/main/pm-execution/skills/strategy-red-team/SKILL.md)；先复述前提、反对意见封顶 3 条与防滑跪/防抬杠双保险借鉴自 [OneWave-AI/claude-skills（`devils-advocate`）](https://github.com/OneWave-AI/claude-skills/blob/main/devils-advocate/SKILL.md)；挑刺轮次上限与已决清单借鉴自 [aaddrick/contrarian](https://github.com/aaddrick/contrarian)；快速/深度双模式借鉴自 [vibeeval/vibecosystem（`premortem`）](https://github.com/vibeeval/vibecosystem/blob/main/skills/premortem/SKILL.md)。它提供的是决策纪律——先查反面、先算失败率、先写止损线——不保证决策更准；异议与未证假设保留原样，不洗白成确定结论。

## 通过 skills.sh 安装

```bash
npx skills add suda25394-crypto/evidence-first-decision-audit
```

## 开源协议

[MIT](LICENSE)
