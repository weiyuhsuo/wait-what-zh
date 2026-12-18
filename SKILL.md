---
name: wait-what-zh
description: "Chinese adaptation of Matt Pocock's /wait-what skill. Translates the original context request and core ASD-STE100 writing rules into pure Chinese syntax rules so models explain a new concept or re-explain a confusing reply clearly without switching to English."
---

请用中文讲清楚目标问题或概念，并严格按后面的写作规则来写。

- 如果用户在本次消息里直接提出了问题或概念，直接针对这个问题从零讲清楚。
- 如果用户没有提出新问题（例如只发 `/wait-what-zh` 或表示没听懂），就把上一条回复重新讲一遍。

写作规则：
1. 先用两三句短话交代背景：这个东西是什么、用来解决什么问题（如果是重讲上一条，先说清上一条的核心对象）。
2. 一词一义：同一个概念全篇固定用同一个词，不要来回换近义词；领域内通用的标准专业词直接保留，不要给它编外号（如果项目里有 `GLOSSARY.md` 或术语表，优先沿用里面的词）。
3. 拆掉长定语：不要堆叠长名词串，也不要在一句里连续叠三个以上「的」。
4. 用主动句写具体动作：少用抽象名词堆砌，直接写清谁读取了什么、做了什么操作、产生什么结果。
5. 短句与顺序：一句只说一个意思，尽量不超过 25 个字；先写条件，再写动作或结果；超过 3 项并列内容分行写。
6. 短段与克制：一段只讲一个主题，每段不超过 6 句话；直接讲字面意思，少用拐弯抹角的修辞和比喻。
7. 直接开始讲，不客套，也不复述上面的规则。
