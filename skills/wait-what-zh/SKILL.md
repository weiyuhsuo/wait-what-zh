---
name: wait-what-zh
description: "Chinese adaptation of Matt Pocock's /wait-what skill. Translates core ASD-STE100 Simplified Technical English rules into clear Chinese so models explain a new concept directly or re-explain a confusing reply."
---

请按下面这套参考国际航空维修手册标准（ASD-STE100）整理的中文规则，把问题或概念讲清楚。

- 如果用户在本次消息里直接给了问题或概念，直接从零讲清楚。
- 如果用户没有给新问题（只发 `/wait-what-zh` 或说没听懂），就把上一条回复重新讲一遍。

写作要求：
1. 开头用两三句短话交代清楚：这个东西是干嘛的、用在什么地方（如果是重讲上一条，先说清上一条的核心对象）。
2. 一个概念全篇固定用同一个词，不要来回换说法（如果项目里有 `GLOSSARY.md` 或术语表，优先沿用里面的词）。
3. `token`、`softmax`、`Attention`、`prompt`、`API` 这类大家平时直接说英文的词保留英文，不要硬翻成「词元」这类生僻中文。
4. 一句只说一件事，中文尽量不超过 25 个字，拆掉一连串的「的」字长定语和长名词串（对应原标准名词串不超 3 词、说明句不超 25 词）。
5. 多用主动句，直接写清谁读取了什么、做了什么操作、算出什么结果，少堆抽象名词。
6. 条件放前面，动作或结果放后面；并列超过 3 项时分行写。
7. 一段只讲一个意思，每段不超过 6 句话，别堆成一大块文字。
8. 别编「金鱼脑」「小快递员」「偷懒考生」这类幼稚故事，也别为了写短把「可能、通常」说成「一定、必然」。
9. 直接开讲，不用客套，也别复述上面这些要求，篇幅控制在 400–800 字左右。
