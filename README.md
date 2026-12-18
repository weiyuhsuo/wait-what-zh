# wait-what-zh

[`mattpocock/skills`](https://github.com/mattpocock/skills) 中 `/wait-what` 的纯净中文适配版 Agent Skill。

原版 `/wait-what` 出自 TypeScript 工程师 Matt Pocock 开源的个人工程 Skill 库（35 万星），全文只有一句话：让大模型先补一点背景，再按国际航空航天维修手册标准 **ASD-STE100（Simplified Technical English）** 重新解释。

直接把原版放进中文对话实测时，GPT-6.3-Astra、Claude Opus 5.5 和 Gemini 4 Carbon 三款主流模型都会直接切回英文回答；而且只给一个英文标准名称，不同模型对原手册细则的把握也不稳定。

因此 `wait-what-zh` 不在 Prompt 正文里提英文标准名，也不夹带特定学科的私货，而是直接把原版的「先补背景」与 ASD-STE100 官方核心写作规范完整翻译并改写成 6 条通用中文规则（外加 1 条防客套约束），适用于任何学科和领域。

## 安装与用法

支持 Claude Code、Codex、Cursor、Antigravity 等 Agent 工具一键安装：

```bash
npx skills add weiyuhsuo/wait-what-zh
```

也可以直接把仓库里的 [`SKILL.md`](./SKILL.md)（或 [`skills/wait-what-zh/SKILL.md`](./skills/wait-what-zh/SKILL.md)）复制到你的技能目录。

1. 第一轮直接带问题提问。例如 `/wait-what-zh 解释一下 XXX`，从零按规则讲清楚。
2. 聊到一半听不懂救场。直接发 `/wait-what-zh`，把上一条回复按规则重讲一遍。
3. 如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的统一用词。

## 中文规则与原版规范对照

| `wait-what-zh` 中文规则 | 对应的原版 `/wait-what` 与 ASD-STE100 官方要求 |
| :--- | :--- |
| 1. 开头两三句短话交代背景 | 原版 `give me a little bit of context` |
| 2. 一词一义，保留领域标准专业词 | ASD-STE100 Words（One word, one meaning + Technical Names） |
| 3. 拆掉长名词串与连续「的」字定语 | ASD-STE100 Noun Clusters（名词串不超过 3 个词） |
| 4. 用主动句写具体动作，少堆抽象名词 | ASD-STE100 Verbs（强制主动语态，避免名词化空洞表达） |
| 5. 一句一意（≤25 字）、先条件后结果、超 3 项分行 | ASD-STE100 Sentences（说明句 ≤25 词、操作句 ≤20 词、条件前置、列表拆项） |
| 6. 一段一主题（≤6 句），直白少修辞 | ASD-STE100 Paragraphs（每段不超过 6 句话，禁止含糊修辞） |
| 7. 直接开讲，不客套，不复述规则 | 大模型输出约束（避免开头寒暄和复读规则） |

## 致谢

本项目为 Matt Pocock 开源仓库 [`mattpocock/skills`](https://github.com/mattpocock/skills) 中 `/wait-what` 的中文适配版本，采用 MIT 协议开源，欢迎按需自由修改。
