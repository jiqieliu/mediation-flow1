# 调解有解 · mediation-flow

> 一个给 AI 用的**民事纠纷调解执行技能**。开口之前先核验权威法源，再按使用者身份分流，全程标注每一条信息能不能当事实用。

适用于租赁押金、宠物伤人、民间借贷、邻里纠纷等常见民事纠纷，支持 Claude Code、WorkBuddy、Cursor、Cherry Studio、Claude Desktop 等支持 Agent Skills 与 MCP 的客户端。

---

## 它解决什么问题

大模型处理纠纷时，有三件事默认会做错，而且用户当场看不出来：

| 默认行为 | 后果 |
|---|---|
| 不查库就引用条号 | 编出一条不存在的条文。当事人拿去谈判，对方律师问"哪一条"，当场失去可信度 |
| 边听边猜使用者是谁 | 第三句话就用错口吻。劝当事人让步的语气，用在了调解员身上 |
| 把"他说"当成事实 | "他说墙面是我弄坏的"被存成事实，后面所有推演都建在沙子上 |

这个技能把这三件事变成硬门：**不通过就不往下走**。

---

## 它怎么走

```text
S00 接入自检  →  S01 身份分流  →  S0 建案 → S1 分类 → S2 补事实
                                → S3 事实梳理 → S4 举证检验
                                → S5 方案测算 → S6 确认 → S7 产出
```

**S00 接入自检**：开口之前先探活法规库与案例库，判五种状态。只有"完全没接入"才阻塞——因为没有任何权威法源时，不许输出带条号的结论。

**S01 身份分流**：只问一句，但必须给第三个出口。真实场景里大量用户说不清自己是谁（帮家人问、社区网格员、业委会），只给两个选项会逼他们随便选一个。

**S0–S7 主干**：每一步都有明确的完成条件，不是聊天流的自然延伸。

---

## 两条完全不同的路径

使用者是谁，决定 AI 是谁。同一起案件，调解员登录和当事人登录，看到的必须是两套东西。

| | 路径 A · 使用者＝调解员 | 路径 B · 使用者＝当事人 |
|---|---|---|
| AI 角色 | 中立参谋 | 他这边的调解员 |
| 目标 | 双方做出知情选择 | 实际到手最多 |
| 金额 | **双侧区间**，不给单值 | 三档 + 让步路径，给倾向 |
| 替人出价 | **禁止** | 允许，但必须有对价 |
| 产出 | 《调解分析备忘》 | 《和解方案书》 / 诉前材料包 |
| 最易犯的错 | 变成给某一方分析，实质选边 | 变成回音壁，用户说什么都顺着说 |

路径 A 最有价值的输出是**重叠区间**：每个争点同时列两侧的依据与可能得数，再标出交集。它让调解员知道双方可能在哪儿成交，但不告诉他该压谁——这是中立的技术形态。

路径 B 的核心是**先站队，再转向**。当事人来的时候是要讨说法的，一开口就劝和会被当成敷衍，甚至是"你被对方收买了"。所以必须先具体确认他占理的条目，再谈不确定性，最后给选择而不是结论。

---

## 快速开始

### 1. 装技能

技能目录需要满足 `<skills_dir>/mediation-flow/SKILL.md` 的结构，**SKILL.md 要在这一层的根上**，不能多套一层目录。

```bash
# Claude Code
git clone --depth 1 https://github.com/<your-name>/mediation-flow.git ~/.claude/skills/mediation-flow

# WorkBuddy（PowerShell / Git Bash）
git clone --depth 1 https://github.com/<your-name>/mediation-flow.git "$HOME/.workbuddy/skills/mediation-flow"
```

也可以直接下载仓库 ZIP，解压到对应 skills 目录。**Claude Desktop** 走设置 → Capabilities → Skills → 上传 ZIP 整包。

装完不需要重启。若技能列表没刷新，完全退出客户端再打开。

### 2. 接两个法律数据库

技能本身**不含数据和凭据**。不接也能跑，但只能走降级模式（不写条号、金额只给区间、结论标记"未核验"）。

**北大法宝**（法规 + 司法案例）— Token 从 https://mcp.pkulaw.com/console 获取：

```json
{
  "mcpServers": {
    "pkulaw-law-item-keyword": {
      "url": "https://apim-gateway.pkulaw.com/mcp-fatiao",
      "headers": { "Authorization": "Bearer YOUR_ACCESS_TOKEN" }
    },
    "pkulaw-law-search": {
      "url": "https://apim-gateway.pkulaw.com/mcp-law-search-service",
      "headers": { "Authorization": "Bearer YOUR_ACCESS_TOKEN" }
    },
    "pkulaw-case-semantic-search": {
      "url": "https://apim-gateway.pkulaw.com/mcp-case-search-service",
      "headers": { "Authorization": "Bearer YOUR_ACCESS_TOKEN" }
    }
  }
}
```

**同花顺法智**（本地类案）— Key 从 https://open.kuaicha365.com/lawskills/ 获取：

```json
{
  "mcpServers": {
    "fazhi-law": {
      "url": "https://bizveris.kuaicha365.com/law_agent/mcp",
      "headers": { "open-authorization": "Bearer YOUR_MCP_KEY" }
    }
  }
}
```

> **最容易踩的一处**：法宝的请求头是 `Authorization`，法智是 `open-authorization`。写成同一个，法智会一直报鉴权失败，现象和"Key 无效"一样。
> 另外：法宝的 URL **末尾不加 `/mcp`**。加了就是 404。

完整配置、各客户端差异、工具名对不上时的适配方法 → [`references/08-install.md`](references/08-install.md)

### 3. 用

直接描述纠纷，不需要说"用调解技能"：

> 房东扣了我 3800 押金，说墙面是我弄坏的，但入住时就有钉孔，他微信承认过。

它会先探活两个库、报"法规 ✓ 判例 ✓"，然后问你那句分流问题。

---

## 它不会做什么

- **不会立刻给你一个金额。** 先核法源、先分流、先补事实。想跳过前面直接要数字的，这个技能不适合你。
- **不会替你编事实。** 你转述的对方说法会被标成"对方立场"（L3），不是事实。
- **不会假装法律意见等于律师意见。** 产出的是分析、区间、方案书草稿，不是判决预测。
- **不承诺结果。** 没有"一定能拿回来""法院会这么判"这种话。
- **单方模式下不会产出"和解协议书"。** 只有对方签字，和解才成立；之前只能叫《和解方案书（待对方签署）》。

> **免责**：本项目是流程与提示工程，不构成法律意见，不替代执业律师。真实纠纷请咨询有资质的律师。技能内置的法条与判例缓存均标注核验日期，法规会变，用前请复核。

---

## 目录

```text
mediation-flow/
├── SKILL.md                    主文件：起手三步、两路径对照、八条高频铁律
├── references/
│   ├── 00-access-check.md      S00 探针、五状态判定、接入引导、预算与缓存
│   ├── 01-role-split.md        身份分流判定表、11 维对照、切换规则
│   ├── 02-path-a.md            调解员路径：三个硬约束、双侧模板、重叠区间
│   ├── 03-path-b.md            当事人路径：让步四层、表达规则、诉讼位置
│   ├── 04-stages.md            S0–S7、信息四级、争议状态机
│   ├── 05-search.md            检索决策表、七条纪律、已验证检索式
│   ├── 06-rules.md             18 条铁律 + 12 个已知缺口
│   ├── 07-templates.md         双侧分析、方案书、证据清单等 8 个模板
│   └── 08-install.md           跨客户端安装、MCP 配置、工具名适配
├── README.md
├── README.en.md
├── CHANGELOG.md
└── LICENSE
```

**加载策略**：`SKILL.md` 只放"不看就会做错"的内容，细节全部下沉到 `references/`，按需读取。避免每次触发都吃掉上万字上下文。

---

## 已知局限

这些是作者明确知道没解决的地方，写在 [`references/06-rules.md`](references/06-rules.md) 里，不藏着：

1. **调解员路径的中立性没有技术保障。** 算出双侧区间，等于同时掌握双方底牌。只能靠约束，没有技术手段。
2. **工具名因接入方式而异。** 内置连接器与自定义 MCP 暴露的工具名不同，必须现场匹配，不能照抄。
3. **两库条文版本不一致时，只能标注并优先信法宝**，没有自动仲裁规则。
4. **适度让幅的 30% 是通用上限**，未按标的额分档细化。
5. **单方模式下 AI 扮演的"对方"只是预演**，真实谈判的反应可能落在预测区间之外。
6. **无 MCP 环境只能降级运行**，能力明显缩水。

如果这些里有你在意的，欢迎提 issue。

---

## 兼容性

| 客户端 | 状态 |
|---|---|
| Claude Code | 原生 skill 格式，直接放 `~/.claude/skills/` |
| Claude Desktop | ZIP 整包上传 |
| WorkBuddy | `~/.workbuddy/skills/`，或装为专家技能 |
| Cursor / Cherry Studio / Dify 等 | 需要手动挂载 SKILL.md 为规则或知识，MCP 配置通用 |
| 网页版 AI（无工具调用） | 只能降级模式，见 `08-install.md` 第四节 |

---

## 贡献

欢迎补判例锚点、补地方规定差异、修事实性错误。

**请勿提交**：真实当事人信息、未脱敏的案件材料、任何 Token 或密钥。收到的 PR 会先过一遍这个。

---

## 许可

[MIT](LICENSE)
