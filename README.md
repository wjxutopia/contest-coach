<div align="center">

# 🏆 contest-coach

**把一场比赛，从一堆散落网页管到「成功提交 + 路演」。**

面向 AI Agent 的通用赛事教练 Skill · 规则拆解 · 侧重分析 · 选题 · 排期 · 提交 · 路演 · 复盘

[![Agent Skill](https://img.shields.io/badge/agent%20skill-markdown-8A2BE2)](SKILL.md)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](#-安装)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](#-安装)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](#-贡献)

[✨ 为什么选它](#-为什么选它) · [⚡ 安装](#-安装) · [🚀 使用](#-使用) · [🧭 七个阶段](#-七个阶段) · [🗂 产出文件](#-产出文件) · [❓ 边界](#-适用与不适用) · [🤝 贡献](#-贡献)

</div>

---

## ✨ 为什么选它

> 比赛信息散在报名页、赛程页、FAQ、公众号里，评分表和截止时间各说各话。**发一个链接，剩下的交给 Agent。**

- 🧭 **全周期覆盖**：① 规则拆解 → ⑦ 复盘，七个阶段按需进入，不必从头走
- 📌 **单一事实源**：规则、截止、评分、提交要求全部沉淀进一份 `赛事档案.md`，后续阶段只读它，不靠记忆
- ⚖️ **先判断值不值得**：go/no-go 评估（硬门槛 → 投入产出 → 机会成本），允许输出「不建议参加」
- 🧪 **打分不拍脑袋**：按评分表逐维 1–5 分 + **加权总分**，评委视角独立批判，不给用户的想法捧场
- 🗓 **倒排排期**：从截止往回排里程碑，黑客松按小时、创作赛按天、长周期赛按周，并留提交缓冲
- 🧾 **提交可核对**：逐项可勾选的 `提交清单.md`；托管模式可代填表，但最终提交必须你单独确认
- 🛡 **安全克制**：敏感信息不落档案、上传前自检 `.env`/密钥/证件号；规则原文与教练推断分开标注
- 🪶 **零依赖**：纯 Markdown，不需要运行时、脚本或联网安装

## 🎬 效果一览

```text
你：帮我看看这个比赛 https://example.com/hackathon
Agent：✅ 已建档 → 赛事/XX黑客松/赛事档案.md
       类型：限时黑客松（48h）｜报名截止 12-25 23:59 UTC+8
       评分：创意 40 / 完成 35 / 商业 25
       待确认 3 项：是否必须用主办方 API、决赛是否现场路演、能否重复提交
       建议下一步：先做 go/no-go，再发散选题
```

```text
你：没点子，做什么方向好？
Agent：点子池 10 个 → 入围候选 3 个（按评分表加权）
       推荐 2 号「校园二手教材流转」（加权 4.35）
       理由：切题 5×40% + 完成度 4×35% + 商业 3×25%
       最大风险：往届同类多，演示需做出差异化
```

```text
你：交什么、在哪交？
Agent：按提交清单核对 7 项，其中 2 项缺失：
       □ 演示视频（≤3 分钟，MP4/H.264）—— 未生成
       □ 代码仓库公开链接 —— 仍是私有
       入口：https://example.com/submit　截止：12-25 23:59 UTC+8
```

---

## ⚡ 安装

纯 Markdown 技能，**复制目录即可**，无需安装依赖。

把下面**整句话**发给你的 AI Agent（Claude Code / Codex / 任何支持 Agent Skills 的 Agent）：

> 请从 GitHub 安装 contest-coach 技能：克隆 https://github.com/wjxutopia/contest-coach ，把整个 `contest-coach` 目录复制到你的用户级 skills 目录（Claude Code 为 `~/.claude/skills/`），并确认 `SKILL.md` 能被正常加载。

### macOS / Linux

```bash
git clone https://github.com/wjxutopia/contest-coach.git
mkdir -p ~/.claude/skills            # Claude Code 用户级技能目录
cp -r contest-coach ~/.claude/skills/
```

### Windows PowerShell

```powershell
git clone https://github.com/wjxutopia/contest-coach.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse contest-coach "$env:USERPROFILE\.claude\skills\contest-coach"
```

> 💡 上面的路径以 Claude Code 为例；其他 Agent 换成各自的 skills 目录即可——Codex 为 `~/.agents/skills/`（以官方文档为准），Cursor、Gemini CLI 等类似。
> 💡 目录名保持 `contest-coach`，与 `SKILL.md` 的 `name` 字段一致；装好后对 Agent 说「帮我看看这个比赛」即可触发。

---

## 🚀 使用

装好后**直接对 Agent 说**：

> 帮我看看这个比赛：`<链接或章程文件>`

更多说法：

| 你说 | 它会做 |
|---|---|
| 「值不值得参加」「要不要报名」 | 先拆规则，再给 go/no-go 评估与替代建议 |
| 「评委看重什么」「该侧重什么」 | 评分权重 × 主办方动机 × 奖项权益 → 投入策略 |
| 「没点子」「做什么方向好」 | 批量发散 → 打分 → 可行性过滤 → 推荐 1 个 |
| 「怎么安排时间」「来得及吗」 | 从截止倒排里程碑，标注谁做、缓冲多久 |
| 「报名怎么弄」「交什么」「在哪交」 | 报名核对 / 提交清单（或托管模式代填表） |
| 「路演怎么讲」「评委会问什么」 | pitch 结构 + 8–12 个追问预演 |
| 「比完了，复盘一下」 | 结果与反馈、判断校验、可复用资产、多投适配 |

## 🧭 七个阶段

| 阶段 | 输入 | 产出 |
|---|---|---|
| ① 规则拆解 | 官网 / 章程 / 公众号文章 | 赛事档案（基本信息、时间线、评分、提交要求、合规红线、待确认清单） |
| ② 侧重分析 | 档案 | 参赛评估（建议 / 谨慎 / 不建议）+ 侧重策略 |
| ③ 选题 | 档案评分表 + 剩余时间 | 点子池 8–12 → 候选 3–5 → 加权打分 → 推荐 1 个 |
| ④ 排期 | 截止时间 + 比赛类型 | 倒排里程碑，小时 / 天 / 周三级粒度 |
| ⑤ 提交 | 档案提交要求 | 提交清单；或托管代填（最终提交由你确认） |
| ⑥ 路演 | 评分表 + 时长 | 逐段脚本 + demo 预案 + 追问预演 |
| ⑦ 复盘 | 结果与评语 | 判断校验、可复用资产、一项目多投适配 |

> 时间紧可以走最短路径：① → ③ → ④ → ⑤，② 和 ⑥ 跳过并在档案里注明。

## 🗂 产出文件

所有产出落在当前工作目录的 `赛事/` 下，一份比赛一个目录：

```text
赛事/
├── 个人资产.md              # 可选：常用工具、作品、可复用素材，跨比赛复用
└── <比赛简称>/
    ├── 赛事档案.md          # 单一事实源：规则、截止、评分、提交要求、变更记录
    ├── 选题记录.md          # 点子池、候选打分、加权总分、决策
    ├── 执行排期.md          # 倒排里程碑与缓冲
    ├── 提交清单.md          # 逐项可勾选的材料与步骤
    ├── 路演准备.md          # 脚本、时间分配、追问预演
    └── 复盘.md              # 结果、判断校验、可复用资产
```

## 🛡 设计原则

- **不编造**：规则、截止、评分、提交要求都带来源（URL 或文档 + 位置）；查不到就写「未查到」进待确认
- **原文与推断分开**：主办方动机、评委偏好等判断统一标注「推断」并给依据
- **假设显式化**：用户不补充信息时，基于已有信息给结论，并逐条标「假设」，不写成事实
- **最终提交单独确认**：托管模式可代填表、传文件，但「点击最终提交」必须单独确认，不与其他确认合并
- **敏感信息不外传**：账号密码、证件号、证件照、密钥不写入档案；上传前扫描待传文件
- **打分保持独立**：模拟评委时先找死穴，不为用户的想法捧场

## 📦 项目结构

```text
contest-coach/
├── SKILL.md                              # 技能指令：阶段路由、七个阶段、全程硬规则
├── assets/                               # 六份产出模板
│   ├── dossier-template.md               # 赛事档案
│   ├── topic-record-template.md          # 选题记录（含点子池、加权总分）
│   ├── schedule-template.md              # 执行排期
│   ├── submission-checklist-template.md  # 提交清单
│   ├── pitch-prep-template.md            # 路演准备
│   └── retrospect-template.md            # 复盘
├── references/                           # 四个 playbook（按需加载）
│   ├── rule-extraction.md                # 采集顺序、多源冲突、隐性规则清单
│   ├── idea-playbook.md                  # 发散、打分、可行性、兜底
│   ├── submission-playbook.md            # 报名核对、双模式、格式坑、提交后核验
│   └── pitch-playbook.md                 # 路演结构、追问预演、复盘
└── README.md
```

## ❓ 适用与不适用

**适用**：某场具体比赛的参赛全流程——有比赛名、链接、章程或已有档案之一即可。

**不适用**：

- 概念科普、与赛事无关的创业咨询、普通投稿、通用日程规划
- 某一届活动的打卡、抽奖、商城等官方页面已有功能（这类需求请用对应活动专用技能）
- 需要替用户完成实名、登录或支付的操作

## 🤝 贡献

欢迎 Issue / PR！流程：Fork → 新建分支 → 改动 → 自测（用一个真实比赛跑「① → ③ → ④ → ⑤」）→ 提 PR。

请保持三个风格：**结论带来源**、**推断有标注**、**模板字段与 playbook 用节名对齐**（不要用编号跨文件引用）。

## 📄 许可

本仓库暂未附加开源许可证文件；如需转载、二次分发或商用，请先开 Issue 联系作者。

<div align="center">

**如果它帮你在某场比赛里省下了时间，欢迎点一个 ⭐ Star！**

</div>
