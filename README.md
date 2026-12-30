# Yuli Skills

> 一套写给 AI 代理（Claude Code / Codex / 豆包工作台）的**可执行方法论技能包**。每个目录是一个 skill：agent 读 `SKILL.md` 即进入工作流，不需要额外解释。

> An executable methodology skill pack for AI agents. Each folder is one skill: the agent reads `SKILL.md` and enters the workflow.

## 这是什么

这里放的是 26 个我自己写的 skill，按「能不能主张著作权」筛过一遍：

| 范围 | 收录 | 说明 |
|---|---|---|
| **Ⅰ 原创** | ✅ 本仓 | 文本、流程、判据由作者撰写，可主张著作权 |
| Ⅱ 汇编蒸馏 | ❌ 不进本仓 | 书籍整理类，底层文本属原作者，仅私有使用 |
| Ⅲ 他人思想 | ❌ 不收录 | 研究对象为他人思想体系 |

## 发布状态

| 状态 | 说明 |
|---|---|
| ✅ 已上线 | `ai-mirror`、`a-share-market-dashboard`、`growth-skill-curator`，文件完整可直接用 |
| 🚧 待补全 | 其余 23 个的正文与引用层，单次 API 提交有体积上限，用附带的 `push-all.sh` 一次推完 |
| ⚠️ 暂缓 | `life-designer` 源文件停在第一章 1.5 节，缺现状盘点、奥德赛计划、蓝图模板，已移入 `01-cognition-thinking/_draft-life-designer/`，不发残缺版本 |

## 认知 · 思维 · 人生 · Cognition & Thinking

| Skill | 一句话 |
|---|---|
| [`ai-mirror`](01-cognition-thinking/ai-mirror/SKILL.md) | 反向提问自查：不问如何成功，问如何注定失败；四维失败清单 → 单点阻断 |
| [`growth-skill-curator`](01-cognition-thinking/growth-skill-curator/SKILL.md) | 成长技能选品师：五维评分口径 + 去滤镜三问 + 署名规范，产出「最值得安装的 N 个成长 skill」榜单（含 `examples/2027-growth-skills.md` 完整示范） |
| `zhe-question-bank` | 提问库：领域问题地图、六类提问、追问链与思维逻辑画像 |
| `life-designer`（暂缓） | 斯坦福人生设计师：分离重力问题、三个奥德赛版本、原型验证（源文件停在 1.5 节，待补全） |

## 玄门 · 命理 · 复盘 · Xuanmen & Cycle Reading

| Skill | 一句话 |
|---|---|
| `xuanmen-kanfa` | 玄门看法：以周易卦象、奇门遁甲、八字为工具的周期推演方法论与执行 SOP |
| `delivery-review-board` | 复盘成功率面板：命中率统计口径、批次台账、已实现/未实现拆分 |
| `xuanmen-keys-kb` | 玄门密钥单页站的信息架构与迭代部署流程 |

## 内容 · 运营 · Content & Operations

| Skill | 一句话 |
|---|---|
| `wenzhang-write-skill` | 公众号长文写作：爆款结构 + 个人风格模板 |
| `wechat-editorial-yuli` | Markdown → 公众号「杂志编号风」全内联排版引擎 |
| `yuliart-kb` | AIGC 图片 Prompt 方法论：骨架、词库、写作 SOP 与常见坑 |
| `selfmedia-kb` | 自媒体与个人 IP 运营知识库 |
| `web-builder-kb` | 经典典籍单页站从 0 到 1 的建站流程 |

## 教育 · 语言 · Education & Language

| Skill | 一句话 |
|---|---|
| `english-lens` | 英语语料镜：翻译 + 双轨取词 + 句式模板抽取 + 1/3/7/15 天复习 |
| `ielts-repository` | 雅思仓库：考官视角 + 教授者视角的问答归档 |

## OPC · 一人公司 · One-Person Company

| Skill | 一句话 |
|---|---|
| `opc-book-kb` | 《把自己做成一家公司》框架索引（书稿正文不入公开仓） |
| `opc-resource-audit` | 八类创始人资源盘点与打分 |
| `opc-niche-positioning` | 三圈交集定位细分市场 |
| `opc-value-proposition` | jobs / pains / gains → 三个价值主张方案 |
| `opc-business-model-design` | 精益画布设计可行商业模式 |
| `opc-mvp-designer` | 最小可行实验与 MVP 规格 |
| `opc-conversion-loop` | 从触达到成交的转化闭环 |
| `opc-dashboard-review` | 用轻量指标体检一人公司经营健康 |
| `opc-asset-ops` | 把可复用产出变成复利资产 |
| `opc-ip-content-creator` | OPC × 个人 IP 的内容体系 |

## 工具 · Tools

| Skill | 一句话 |
|---|---|
| [`a-share-market-dashboard`](06-tools/a-share-market-dashboard/SKILL.md) | A股大盘行情与资讯 Dashboard |
| `book-to-skill-creator` | 书籍 → 知识 Skill 的转换引擎（带原文锚点） |

## 怎么用

```bash
# Claude Code
git clone https://github.com/Spinozaivan/yuli-skills.git ~/.claude/skills/yuli

# 豆包工作台 / 其他 agent 环境
# 把需要的 skill 目录复制进 .user_skills/ 即可
```

也可以不安装：直接把某个 `SKILL.md` 的路径丢给 agent，让它读完再开始干活。

## 设计原则

1. **一次只问一个问题。** 所有带访谈流程的 skill 都遵守这条，避免把对话变成问卷。
2. **先压到可观察粒度。** 目标太宏大就先拆小（「运营个人品牌」→「每周更新 2 篇」），否则后面的判断全是空转。
3. **只阻断一条。** 自查类 skill 输出的是单点动作，不是二十条待办。
4. **状态落盘。** 涉及长期追踪的复盘、语料、提问库，都写回文件，下一次接着跑。

## 已知限制

- `english-lens` 缺 `build.py` / `serve.sh` / `vocab.json` 等运行文件，克隆后需补数据层
- `xuanmen-keys-kb` 缺站点 `index.html` 与构建脚本，目前是流程文档
- `wenzhang-write-skill` 引用的 `writing-methods.md` 未随包
- `life-designer` 为残稿，正文停在 1.5 节，未计入上线数量
- 所有含真实姓名、账号、本机路径的内容已替换为 `<local-path>` / `<email>` 等占位符

## 许可

MIT。文档与流程可自由使用、修改、商用；**不包含**任何书籍摘编内容。
