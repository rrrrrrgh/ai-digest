# 语音助手和本地推理，这波AI项目有点意思。

这期是电脑没人看着时自动出的「速报」：项目介绍已经翻成中文，配了图和演示，但我不吹彩虹屁——想看带梗的精读版，等你打开电脑叫我一声。

> 筛选只看三件事：涨星速度、新鲜度、是不是真能上手。介绍来自项目 README 的翻译整理，原文放在每张卡片下面一行，方便你核对。

## 1. 🔭 freefall
`walidboulanouar/freefall` · ★3.3万 · +7039/天 · Python · 5 天龄

**给电脑装个语音+屏幕小助手，动嘴它就动手。**

**为啥值得看**

- 一天涨七千星，是当下最热的开源语音代理。
- 任何模型都能接，包括跑在自己电脑上的。
- Windows/Linux 刚出预览，尝鲜风险自己掂量。

**上手难度**：装个 Python 环境就能跑；要 Mac

> 💡 可以先这么玩：先装 Mac 版，接上自己的 API Key，对着它说一句“帮我打开备忘录写三行”。

[打开 GitHub](https://github.com/walidboulanouar/freefall)

## 2. 🔭 dsh-purge
`kingcharleslzy-ai/dsh-purge` · ★2.0万 · +315/天 · JavaScript · 2 个月龄

**给 DeepSeek Harness 装个社区版管家，管状态、提示词和回滚。**

**为啥值得看**

- 一天涨三百多星，说明 DSH 用户正被拒答和更新问题折腾。
- 社区独立维护，上游出问题有人接手，还保留 MIT 许可证。
- 适合懒得折腾的 Desktop/Web 用户；TUI 或 headless 用户先别装。

**上手难度**：装个 Node 就能跑

> 💡 可以先这么玩：先在 Desktop 或 Web 里装好 DSH，再用它跑一次状态诊断，看当前 profile 对不对。

[打开 GitHub](https://github.com/kingcharleslzy-ai/dsh-purge)

## 3. 🔭 basalt
`jesdga95/basalt` · ★8.5k · +116/天 · C++ · 2 个月龄

**专给 Blackwell 显卡跑大模型的本地推理引擎，像给新显卡配的专用油门。**

**为啥值得看**

- Blackwell 是新卡，能跑它的本地引擎还不多
- 显存不够时把 MoE 专家放内存，省得换卡
- 接口兼容 OpenAI，老工具改个地址就能用

**上手难度**：要显卡，显存越大越好

> 💡 可以先这么玩：先翻 README 的 platforms 页，确认你的卡算力和系统在支持列表里，再动手装。

[打开 GitHub](https://github.com/jesdga95/basalt)

## 4. 🔭 Luna-Translator
`VUILabsAI/Luna-Translator` · ★8.7k · +166/天 · TypeScript · 7 周龄

**像给视频通话实时加字幕和同声传译的开源工具，说话就能翻**

**为啥值得看**

- 八天涨到八千多星，语音同传赛道正被大模型带火
- 支持 Luna、OpenAI、Gemini 三家接口，不绑死一家
- 有公开基准测试和 29 秒演示，适合想验证效果的人

**上手难度**：要装 App，手机端折腾；装个 Node 就能跑

> 💡 可以先这么玩：用手机浏览器打开项目网页版，填个 API Key，对着说一句中文看英文字幕

[打开 GitHub](https://github.com/VUILabsAI/Luna-Translator)

---

速报只解决「不漏」。精读版会解释这东西到底能干嘛、坑在哪、你该不该动手。

_AI 项目雷达 · 第 20 期（自动速报）· 2026-12-19_