# wait-what-zh

[`mattpocock/skills`](https://github.com/mattpocock/skills) 中 `/wait-what` 的中文适配版 Agent Skill。

原版 `/wait-what` 出自 TypeScript 工程师 Matt Pocock 开源的 35 万星个人工程 Skill 库，全文只有一句话：让大模型改用国际航空航天维修手册标准 **ASD-STE100（Simplified Technical English）** 重新解释听不懂的技术内容。这套标准原本用来写飞机维修手册，讲究短句、主动语态、一词一义和具体动作。

把原版直接放进中文技术对话里实测，GPT-6.3-Astra、Claude Opus 5.5 和 Gemini 4 Carbon 三款模型都会直接切回英文回答；而且只丢一个英文标准名，不同模型（尤其是国产模型）对原手册细则的记忆参差不齐。`wait-what-zh` 直接把 ASD-STE100 官方手册里的核心写作规则翻译并按中文句法写进了 `SKILL.md`：

1. 词汇与名词串约束。一词一义，拆掉超过 3 个词的名词堆叠和连续「的」字长定语，同时保留 `token`、`softmax`、`API` 等业内通用英文术语不硬翻。
2. 动词与句式约束。用主动语态把抽象名词拆回具体动作，一句只说一件事（中文尽量控制在 25 字以内），先写条件再写动作或结果，超过 3 项并列改用短列表。
3. 段落与边界约束。一段只讲一个主题且不超过 6 句话，不强行编幼稚拟人故事，也不把「可能/常见」说成「必然/一定」。

## 安装与用法

支持 Claude Code、Codex、Cursor、Antigravity 等 Agent 工具一键安装：

```bash
npx skills add weiyuhsuo/wait-what-zh
```

也可以直接把仓库里的 [`SKILL.md`](./SKILL.md)（或 [`skills/wait-what-zh/SKILL.md`](./skills/wait-what-zh/SKILL.md)）复制到你的技能目录：

1. 第一轮直接带问题提问（推荐）。例如 `/wait-what-zh KV Cache 到底在缓存什么？` 或「问题：XXX，我没听懂这个问题，用 `wait-what-zh` 讲一下」。
2. 聊到一半听不懂救场。直接输入 `/wait-what-zh`，模型会自动把上一条晦涩回复按规则重讲一遍。
3. 如果项目里有 `GLOSSARY.md` 或术语表，模型会优先沿用里面的统一用词。

## 中文场景实测对照

在同一道中文技术问题（`KV Cache 到底在缓存什么？为什么既能提速，又特别吃显存？`）和统一 `medium` 推理档位下，三款主流模型复用各自首答后的实测对比：

<table>
  <thead>
    <tr>
      <th>模型</th>
      <th>方式</th>
      <th align="center">输出语言</th>
      <th align="right">字数</th>
      <th align="right">超 40 字长句</th>
      <th>实际表现</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3"><b>GPT-6.3-Astra</b></td>
      <td>原版 <code>/wait-what</code></td>
      <td align="center">英文</td>
      <td align="right">449 词</td>
      <td align="right">0%</td>
      <td>直接切换为英文回答</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">中文</td>
      <td align="right">1,492</td>
      <td align="right">0%</td>
      <td>编「记性差的作家 / 笔记本 / 书桌」故事，漏掉旧向量为何不变</td>
    </tr>
    <tr>
      <td><b><code>wait-what-zh</code></b></td>
      <td align="center"><b>中文</b></td>
      <td align="right"><b>825</b></td>
      <td align="right"><b>0%</b></td>
      <td><b>中文短句直给，无幼稚比喻，核心机制完整</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Claude Opus 5.5</b></td>
      <td>原版 <code>/wait-what</code></td>
      <td align="center">英文</td>
      <td align="right">743 词</td>
      <td align="right">0%</td>
      <td>直接切换为英文回答</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">中文</td>
      <td align="right">799</td>
      <td align="right">10.0%</td>
      <td>讲「小本子记理解」，误把因果限制说成「后面不改前面意思」</td>
    </tr>
    <tr>
      <td><b><code>wait-what-zh</code></b></td>
      <td align="center"><b>中文</b></td>
      <td align="right"><b>626</b></td>
      <td align="right"><b>0%</b></td>
      <td><b>中文短句直给，准确改回「不改变前面 token 的计算结果」</b></td>
    </tr>
    <tr>
      <td rowspan="3"><b>Gemini 4 Carbon</b></td>
      <td>原版 <code>/wait-what</code></td>
      <td align="center">英文</td>
      <td align="right">531 词</td>
      <td align="right">0%</td>
      <td>直接切换为英文回答</td>
    </tr>
    <tr>
      <td>直接喊「说人话」</td>
      <td align="center">中文</td>
      <td align="right">1,046</td>
      <td align="right">17.5%</td>
      <td>讲「金鱼脑每写完一个字就失忆」，漏掉因果掩码与头数</td>
    </tr>
    <tr>
      <td><b><code>wait-what-zh</code></b></td>
      <td align="center"><b>中文</b></td>
      <td align="right"><b>840</b></td>
      <td align="right"><b>2.4%</b></td>
      <td><b>中文短句直给，长难句大幅压低，核心机制完整</b></td>
    </tr>
  </tbody>
</table>

## 致谢

本项目为 Matt Pocock 开源仓库 [`mattpocock/skills`](https://github.com/mattpocock/skills) 中 `/wait-what` 的中文适配版本，采用 MIT 协议开源，欢迎按自己常用领域的术语习惯自由修改。
