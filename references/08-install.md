# 移植与安装（换客户端、换机器时看这一份）

本文件解决一件事：**这个技能换一个 AI、换一台机器之后，怎么让它真的跑起来。**

文档里的探针写成 `mcp__pkulaw__get_law_article`，那是因为默认环境装的是**内置连接器**，连接器名恰好叫 `pkulaw`。换到别的客户端，工具名一定不同。**照抄工具名调用会失败，失败后误判成"库挂了"是本技能最常见的误诊。**

---

## 一、装到哪里

| 客户端 | 目录 | 说明 |
|---|---|---|
| WorkBuddy | `~/.workbuddy/skills/mediation-flow/` | 解压 zip，得到 `mediation-flow/SKILL.md` |
| Claude Code | `~/.claude/skills/mediation-flow/` | 同上，格式原生兼容（YAML frontmatter + references） |
| Claude Desktop | 设置 → Capabilities → Skills → 上传 zip | 整包上传，不要解压后逐个传 |
| Cursor / 其他 Agent 环境 | 该环境的 skills 目录或 `.cursor/rules` | 若无 skills 机制，见第四节 |
| 网页版 AI（ChatGPT / 豆包 / Kimi 等） | 无 skills 机制 | 见第四节，能力会降级 |

**装完不需要重启会话**（WorkBuddy 与 Claude Code 均实测如此）。若工具/技能列表未刷新，完全退出客户端再打开。

目录结构必须是：

```text
mediation-flow/
├── SKILL.md
└── references/
    ├── 00-access-check.md
    ├── ...
    └── 08-install.md
```

`SKILL.md` 必须在这一层的**根**，不能多套一层 `mediation-flow-main/`。多套一层是解压 GitHub zip 最常见的错，症状是技能列表里根本看不到它。

---

## 二、两个 MCP：必须先接，否则 S00 直接阻塞

没有这两个库，本技能只能给"一般应该这样"，给不了"北京西城区法院去年这类案子怎么判"。S00 会判 `NO_CRED` 并停下。

### 2.1 北大法宝

**取 Token**：https://mcp.pkulaw.com/console → 创建应用 → 开通服务 → 密钥管理取 Access Token
（新用户有免费试用额度；余额与充值：https://mcp.pkulaw.com/console/points）

**通用配置**（Claude Code / Cursor / Cherry Studio / Dify 等，写入 mcp.json）：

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

最小可用集就是上面三个：**精准查法条**（`/mcp-fatiao`）、**法规语义检索**（`/mcp-law-search-service`）、**案例语义检索**（`/mcp-case-search-service`）。其余六个（关键词检索、法条识别、案号识别、引用校验、加超链）按需再加。

全部九个 server 的完整 JSON 在 https://mcp.pkulaw.com/docs?doc=mcp-integration ，官方会随服务更新，以页面为准。

**三个必看的坑：**

1. **URL 末尾不加 `/mcp`。** 官方原文："不需要在 URL 末尾添加 /mcp 后缀"。加了就是 404。
2. **WorkBuddy 自定义接入时 `type` 必须是 `"streamableHttp"`，H 大写。** 其他客户端（Claude Code / Cursor）不需要 `type` 字段，写 `url` + `headers` 即可。
3. **WorkBuddy 优先用内置连接器**（连接第三方应用 → 管理连接器 → 北大法宝 → 一键连接），只有内置不可用或要自定义服务组合时才走 JSON。

**CLI 兜底**（客户端能跑 shell 时最可靠，零 LLM 消耗、返回原始 JSON）：

```bash
npm install -g @pkulaw/mcp-cli
pkulaw-mcp auth login --authorization "Bearer YOUR_TOKEN"
pkulaw-mcp search_law_articles "劳动合同解除"
pkulaw-mcp search_cases "房屋租赁纠纷"
```

### 2.2 同花顺法智

**取 Key**：法智开放平台 https://open.kuaicha365.com/lawskills/ → 注册 → 生成 API Key
（内测期新用户有免费调用次数；与"快查企业数据"共用同一个 Key）

**配置**：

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

> **最容易错的一处：请求头名是 `open-authorization`，不是 `Authorization`。**
> 法宝用 `Authorization`，法智用 `open-authorization`。写成统一的 `Authorization`，法智会返回鉴权失败，而现象看起来像"Key 无效"，让人反复重新生成 Key。
> 参考：https://open.kuaicha365.com/doc-center/mcp-manual

---

## 三、工具名不一致怎么办（重要）

接入后**第一件事是列工具清单**，不是直接调用。

| 能力 | 默认环境（内置连接器） | 自定义 MCP 下大致落在 |
|---|---|---|
| 精准查法条（法规名+条号） | `mcp__pkulaw__get_law_article` | `pkulaw-law-item-keyword` 这个 server 暴露的工具 |
| 查额度 | `mcp__pkulaw__get_points_balance` | 多数自定义 server **不暴露**，改为去控制台看 |
| 法规语义检索 | `mcp__pkulaw__search_laws_by_keyword` | `pkulaw-law-search` |
| 案例语义检索 | `mcp__pkulaw__search_cases_by_keyword` | `pkulaw-case-semantic-search` |
| 法智查法条 | `mcp__fazhi-law__legal_article_search` | `fazhi-law` server 下的法条类工具 |
| 法智查案例 | `mcp__fazhi-law__case_search` | `fazhi-law` server 下的案例类工具 |

**匹配规则**（照这个做，不要靠名字猜）：

1. 列出全部可用工具（客户端界面可见，或 `tools/list`）
2. 读每个工具的 **description**，按能力匹配：能"给定法规名+条号返回原文"的就是探针 A 要的
3. 参数名也要现场看：可能叫 `law_title` / `article_number`，也可能叫 `title` / `article` / `keyword`
4. 匹配不到 → 按 `NO_CRED` 处理并说明"该能力在当前接入方式下不可用"，**不要用别的工具硬凑**

`get_points_balance` 缺失是**正常现象**，不构成阻塞。判 `EXHAUSTED` 改为看调用报错里的额度提示，或让用户自己去控制台查。

---

## 四、完全没有 MCP 的环境怎么办

网页版 AI、无工具调用能力的客户端，只能走降级模式。**这是允许的，但必须明示，不许假装核验过。**

降级模式四条：

1. **一律不写条号。** 说"押金扣减需要有合同约定或正当理由，这是《住房租赁条例》层面的规则"，但不写"第几条"——写不出可点原文的条号，就是在编。
2. **金额只给区间，且标注"区间来自一般经验，非本地类案"。**
3. **每条结论开头标 `【未核验】`。** 用户看得到信息条件，才谈得上知情选择。
4. **主动告知补全路径**：把 `08-install.md` 第二节的配置和 Token 入口原样给用户，一次说清，不重复催。

**降级模式不能做的**：出《和解方案书》里引用具体条文、预测法院会怎么判、给精确到个位数的金额。

---

## 五、接入后的自检（照抄执行）

```text
1. 列工具清单，确认存在：查法条 / 查法规 / 查案例 三类能力
2. 探针 A：用你匹配到的"查法条"工具，查《民法典》第 734 条
   → 返回原文（含条文内容）＝通
3. 探针 B：查《民法典》第 734 条的法条链接能否点开（法宝返回里有官方链接）
   → 有链接＝可溯源
4. 探针 C：法智查同一条文，与法宝原文比对
   → 一致＝两库同版本；不一致＝有一边旧了，标注并优先信法宝
5. 探针 D：法智查案例，area 填一个具体城市，size=5
   → 返回带 caseNo 的数组＝通
6. 按 caseReason 过滤，剔除与本案由无关的条目
```

五条探针全过 → `READY`。缺判例能力 → `PARTIAL`。一个都没有 → `NO_CRED`，走第四节降级。

---

## 六、给用户的安装说明模板

用户问"我要把它给别人用，怎么弄"时，按这三句答，不要展开成长文档：

> 1. 只要一个文件：`mediation-flow.zip`，解压到对方客户端的 skills 目录（WorkBuddy 是 `~/.workbuddy/skills/`，Claude Code 是 `~/.claude/skills/`）。
> 2. **技能本身不带数据。** 对方必须自己接北大法宝和同花顺法智两个 MCP，用他自己的 Token。配置在本目录 `08-install.md` 第二节。
> 3. 不接也能用，但只能走降级模式：不写条号、金额只给区间、结论标【未核验】。

**不要说"装上就能用"**——那是让用户在第一次提问时就撞上 `NO_CRED`，然后以为是你给的包坏了。
