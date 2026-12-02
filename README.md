<p align="center">
  <img src="assets/banner.svg" alt="BIG-PR-TIME · 大 PR 时代 — 读懂论文，核实链接，写好文案" width="100%" />
</p>

<p align="center">
  <strong>让好工作，被更多人看见。</strong><br />
  从一篇论文，到一段有内容、有人味的中文科研宣传。
</p>

<p align="center">
  <a href="#quick-start">快速开始</a> ·
  <a href="#five-voices">五种话术</a> ·
  <a href="#inspiration">灵感原图</a> ·
  <a href="#updates">后续 Update</a> ·
  <a href="SKILL.md">Skill 说明</a>
</p>

---

给它 **PDF、arXiv、DOI 或项目链接**，让 Agent 读懂工作、核实资源，再写出适合研究群和社交平台的文案。既能介绍新工作，也能接着自己的旧作写后续 **update**。

| 📖 先读懂 | 🔗 再核实 | ✍️ 写得自然 |
| :--- | :--- | :--- |
| 问题、思路、结果与局限 | Paper · Project Page · GitHub · HF Papers | 五种话术，保留事实，调整表达 |

<a id="quick-start"></a>

## ⚡ 快速开始

**1 · 安装到 Codex**

```bash
git clone https://github.com/titanwings/BIG-PR-TIME.git "${CODEX_HOME:-$HOME/.codex}/skills/big-pr-time"
```

**2 · 新开一个会话，给它论文**

```text
用 $big-pr-time 读这篇论文，写一版适合发研究群的中文宣传：
【论文链接或 PDF 路径】

这是我们自己的工作，用自然聊天口吻，帮我查找并核实相关资源链接。
```

也可以直接说「用大 PR 时代写一下」。需要 Agent 具备论文阅读和联网能力；文末只放已经核实的资源入口。

<details>
<summary><strong>使用 Claude Code，或其他支持 Skill 的 Agent？</strong></summary>

在 Claude Code 的个人 skills 目录安装：

```bash
git clone https://github.com/titanwings/BIG-PR-TIME.git "$HOME/.claude/skills/big-pr-time"
```

用 `/big-pr-time` 调用，详见 [Claude Code 官方 Skills 文档](https://code.claude.com/docs/en/skills)。其他支持 `SKILL.md` 的 Agent 可按各自技能目录规范放置整个仓库。

如果目标目录已有安装，先检查本地修改，再更新现有仓库。

</details>

<a id="five-voices"></a>

## 🎙️ 同一份工作，五种开场

| 话术 | 怎么开口 | 适合什么时候 |
| :--- | :--- | :--- |
| **学术交流** | 「向大家介绍一下我们最近的工作……」 | 研究群、同行交流 |
| **自然聊天** | 「我们反复遇到一个问题，当时就在想……」 | 个人账号、熟悉的社群 |
| **成果发布** | 「这次想和大家分享的是……」 | 新论文、新项目、新资源 |
| **问题导向** | 「想借这项工作，聊一个我们很在意的问题……」 | 先把研究动机讲清楚 |
| **后续 update** | 「给之前分享过的工作，更新一下进展……」 | 新实验、新版本、开源进展 |

**[查看五版完整模板 →](references/templates.md)**

默认约 500–800 汉字，也可指定长度。模板中的【】是可替换内容；正式写稿时会填入有来源的事实。

<a id="inspiration"></a>

## 💡 从这张图开始

借鉴它的叙述节奏：**打招呼 → 讲问题 → 讲工作 → 谈展望 → release 与互动邀请**。

<p align="center">
  <a href="assets/pr-inspiration.jpg">
    <img src="assets/pr-inspiration.jpg" alt="中文科研宣传话术参考截图，包含四个 emoji 工作段落与文末论文、项目、代码和 HF Papers 入口" width="460" />
  </a>
  <br />
  <sub>话术与排版参考 · 原图保留署名 · 点击查看大图</sub>
</p>

截图为参考素材，图中署名为 **@GenAI_is_real**，并非本 Skill 的生成结果。我们沿用其中的四个正文小标，将内容抽象为适用于不同研究方向的写作结构：

| 📦 | 📊 | 🔄 | 🚀 |
| :--- | :--- | :--- | :--- |
| 具体做了什么 | 有什么证据 | 怎样进一步推进 | 值得分享的发现 |

四段可以放方法、资源、实验、分析或局限，不需要凑出四项创新。文末按实际情况附上 **📄 Paper · 🌐 Project Page · 💻 GitHub · 🤗 HF Papers**。

<a id="updates"></a>

## 🔄 旧工作，也值得好好更新

接着上次的故事，讲清楚 **这次新了什么、为什么改、有什么新证据**。

```text
用 $big-pr-time，为我们之前的工作写一段后续 update。

原论文 / 旧项目页：【链接】
新版本 / 更新记录：【链接或附件】
这次变化：【新增内容、修改原因、补充结果】
Release 状态：【代码、数据、权重等分别说明】

自然地承接旧工作，把这次新增的内容讲清楚。
```

旧贡献与新进展会分开表述；不同测试集上的数字会交代各自条件，不直接写成“效果提升”。

<details>
<summary><strong>📝 更多调用方式</strong></summary>

**同一项工作，试试三种口吻：**

```text
用 $big-pr-time，根据这篇论文生成三版：学术交流、自然聊天、问题导向。
【论文链接或 PDF 路径】
事实保持一致，只调整话术；每版控制在 600 字左右。
```

**分享别人的工作：**

```text
用 $big-pr-time，读这篇论文，写一版第三方分享口吻的中文介绍。
【论文链接或 PDF 路径】
用“作者 / 团队”表述，保留核心思路和实验条件。
```

只有论文也可以开始。update 如果缺少关键的新旧差异，会先查版本记录；查不到时再询问必要信息。

</details>

<details>
<summary><strong>🔎 内容与链接如何核实</strong></summary>

1. **读内容。** 识别论文与版本，阅读问题、方法、结果和局限，为关键结论保留来源。
2. **找入口。** 从论文首页、脚注、项目页和仓库交叉查找，必要时按论文标题或标识定向搜索。
3. **核身份与状态。** 确认链接属于同一项工作，分别检查代码、权重、数据等资源的实际发布状态。
4. **写成文案。** 用选定口吻组织内容，末尾给出已经核实的资源入口。

缺失链接会省略。HF 模型页、数据集页或 Space 不会冒充 HF Papers；第三方代码不会冒充官方实现；只有仓库入口时，不会自动宣称代码已发布。

详细规则见 [论文与资源链接核实](references/paper-links.md)。

</details>

<details>
<summary><strong>📁 文件与使用条件</strong></summary>

```text
BIG-PR-TIME/
├── SKILL.md                    # 阅读、写作、update 与成稿检查
├── README.md                   # 项目介绍与快速开始
├── agents/openai.yaml          # Codex 展示名称与默认提示
├── assets/
│   ├── banner.svg              # 项目横幅
│   └── pr-inspiration.jpg      # 原始参考截图
└── references/
    ├── templates.md            # 五种完整话术
    └── paper-links.md          # 来源、链接与发布状态核实
```

- 由支持 `SKILL.md` 的 Agent 执行，无额外 Python 包、独立服务或专用 API Key 依赖。
- 无法联网时仍可根据提供的正文写稿，但会说明链接未能在线核实。
- 只读到摘要时，会限制结论范围并说明材料限制。
- 默认生成文案；发送到社交平台需要用户另外提出发布请求。
- 这里的 PR 指科研成果宣传。Skill 调用名为 `big-pr-time`。

</details>

---

<p align="center">
  <strong>研究做扎实，分享也讲清楚。</strong><br />
  如果这个 Skill 对你有帮助，欢迎点个 ⭐，也欢迎分享你的使用体验。
</p>
