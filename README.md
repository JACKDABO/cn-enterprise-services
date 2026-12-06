# 企业注册到拿证线上办理·AI一技通 / China Enterprise Admin Copilot

一个开源的 Agent Skill：把中国大陆公司的**变更、注销、年报、许可、银行、税务**这些政务事项，从"不知道该问谁"整理成可执行的分步清单。

An open-source Agent Skill for running mainland China company admin work — registration changes, deregistration, annual filings, licences, corporate bank accounts and tax — as step-by-step checklists an AI agent can actually follow.

[中文](#中文) · [English](#english)

---

## 中文

### 这是什么

不是政策汇编，也不是代办广告。它解决的是**"下一步点哪里、要带什么、会被什么卡住"**这三个具体问题。

作者本人以经办人身份，完整跑通过：

- 公司住所迁移 + 经营范围增项（全程线上，零代办费，一个晚上填完）
- 一般注销（含税务非正常户解除、历史逾期补报、45 日债权人公告）
- 对公账户预留法人/印鉴/网银变更（银行柜台实测清单）
- 食品经营许可与预包装食品备案的区分与办理

这些经验被抽象成**跨省通用的判断逻辑**，地方页面细节单独放在 `references/06-region-notes.md`，不硬编码成"某省的按钮位置"。

### 解决什么痛点

| 痛点 | 本 Skill 的做法 |
|---|---|
| 搜不到全国统一的变更入口 | 告诉你"国家定规则、各省做入口"，并给定位方法 |
| 不是法人/联络员，登录就被拦 | 三条身份路径 + 电子执照授权链路 |
| 经营范围搜不到想写的词 | 讲清"规范条目 + 许可项目"的映射关系 |
| 地址被反复退回 | 下拉拼装规则 + 三处一致原则 + 退回补交流程 |
| 办完工商就以为结束 | 下游联动清单（税务/社保/银行/许可/商业侧） |
| 银行跑三趟 | "缺一件当天办不成"的归集核对法 |
| 注销卡在非正常户 | 税务线与工商线并行的倒排时间表 |

### 安装

**Claude Code / 兼容 Agent Skills 的客户端**
```bash
git clone https://github.com/<your-account>/cn-enterprise-services.git \
  ~/.claude/skills/cn-enterprise-services
```

**Cursor / VS Code Copilot**
把整个目录放进项目的 `.github/skills/` 或用户级 skills 目录即可，客户端会自动读取 `SKILL.md` 的 frontmatter。

**通用方式（任何支持 SKILL.md 的 Agent）**
下载 zip → 解压 → 保证目录名与 `SKILL.md` 里的 `name` 一致（`cn-enterprise-services`）→ 放进该客户端的 skills 目录。

**炉子 / 其他国产 Agent 客户端**
在"发布管理 / 导入 Skill"里上传 zip 包，元信息按 `references/publish-metadata.md` 里的四要素文案填写。

### 目录结构

```
cn-enterprise-services/
├── SKILL.md                          # 主入口：心智模型、全国入口、七步工作流
├── README.md
├── LICENSE
├── CHANGELOG.md
├── references/
│   ├── 01-change-registration.md     # 变更登记全流程
│   ├── 02-deregistration.md          # 注销（简易/一般）
│   ├── 03-bank-account.md            # 对公账户与印鉴
│   ├── 04-licenses.md                # 许可与备案
│   ├── 05-pitfalls-faq.md            # 坑点速查
│   ├── 06-region-notes.md            # 地方差异怎么摸
│   └── publish-metadata.md           # 发布用元信息文案
└── examples/
    └── change-registration-checklist.md
```

### 内容边界

- ✅ 全国统一的法规时限、系统权限规则、材料逻辑
- ✅ 已被验证的操作顺序与卡点
- ⚠️ 地方页面细节标注来源省市，**不外推到其他地区**
- ❌ 不提供税务筹划、不预测审批结果、不代填虚假材料
- ❌ 不涉及港澳台（登记体系完全不同）

### 免责声明

本仓库内容为经验整理，**不构成法律、税务或合规意见**。政策会变、各地口径不一，正式办理前请以当地主管部门当期要求为准。因使用本内容产生的后果由使用者自行承担。

---

## English

### What this is

Not a policy digest, not an agency ad. It answers three concrete questions: **where do I click next, what do I bring, and what will block me.**

The author personally completed, as the authorised handler:

- Registered-address relocation + business-scope expansion (fully online, zero agency fee, one evening)
- General deregistration, including clearing an abnormal tax status, back-filing overdue returns, and a 45-day creditor notice period
- Corporate bank account updates (legal rep, seal card, online banking) — checklist verified at a real counter
- Food business licence vs. pre-packaged food filing

The judgement logic is abstracted to be province-agnostic; local UI details live in `references/06-region-notes.md` instead of being hardcoded.

### Who it's for

- Foreign founders and expat owners of a mainland China company who can't read the portals fluently
- Solo founders acting as their own admin
- Bookkeepers and office managers handling multiple entities
- Anyone who has been rejected twice for the same address format

### Install

Same as above — drop the folder into your client's skills directory and keep the folder name identical to `name` in the frontmatter (`cn-enterprise-services`).

Compatible with Claude Code, Cursor, VS Code Copilot, and any client implementing the Agent Skills convention (`SKILL.md` + `references/`).

### Scope

Mainland China only. Hong Kong, Macao and Taiwan use entirely different registration systems and are out of scope.

### Disclaimer

Experience notes, **not legal, tax or compliance advice**. Policies change and local practice varies; always confirm with the competent local authority before filing. Use at your own risk.

---

## License

MIT — free to use, modify, and redistribute, including commercially. See [LICENSE](LICENSE).

## Contributing

如果你在别的省市跑通过同类流程，欢迎补充 `references/06-region-notes.md`：写清省市、平台名称、字段结构、附件限额、踩到的坑，不要带任何真实企业名、信用代码、身份证号、手机号。

If you've completed a similar process in another province or city, contributions to `references/06-region-notes.md` are welcome. Please **strip all real company names, credit codes, ID numbers and phone numbers** before submitting.
