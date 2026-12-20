# Impor 发布作战图（零预算版）

写于 2026-12-20。当前事实：`impor-core`、`impor-source`、`Impor` 三个仓库 0 star，`impor-lang` 1 star，外部用户 0。代码、许可证、安装包、在线编辑器、审计页都已就位——**唯一缺的是"有人知道它存在，并且有一个点进来的理由"**。

---

## 一、先明确卖什么（三句话，不许改）

1. **45 毫秒启动**：同一台机器上跑 hello，Impor 45 ms，CPython 266 ms（实测中位数，可复现）。
2. **AI 写的东西先审计再运行**：每条错误都是 `level/code/line/message/why/fix/doc` 七字段，宿主读 JSON 就能决定放行还是退回。
3. **Apache-2.0 真开源，名字和图标保留**：可以 fork、可以改、可以商用，但不能叫 Impor——这是 `TRADEMARK.md` 写明的。

不要写"比 Python 快"，会被抓；写"启动快 5.9 倍、递归快 1.7 倍、循环慢 3.2 倍"，输的那项主动写出来。

---

## 二、四个免费渠道，按性价比排序

| 渠道 | 发什么 | 为什么 | 风险 |
|---|---|---|---|
| V2EX「分享创造」 | 中文长帖（下方草稿 A） | 中文开发者密度最高，认真做的东西会有反馈 | 灌水标签；必须一次说清"我自己做的" |
| Hacker News（Show HN） | 英文短帖（草稿 B） | 一个首页位置能带来几十 star；要美西时间早上发 | 语气一浮夸就被踩 |
| Reddit r/ProgrammingLanguages | 英文技术帖（草稿 C） | 这里的人真的会读实现 | 需要先参与几条讨论再发 |
| HelloGitHub 自荐 | 一段项目简介 + 仓库链接 | 国内最大的"发现开源小项目"入口 | 排队，可能几周 |

知乎/即刻/B站作为二次分发，转发同一篇长帖，不单独写新文案。

---

## 三、草稿 A：V2EX「分享创造」

> **标题：我做了一门中文友好的编程语言 Impor，启动 45 毫秒，还带一个"AI 审计"层**
>
> 七年级，没系统学过编程，靠 AI 和自己死磕写出了这门语言，现在 5.17 版。它不是一个玩具 demo：
>
> - C99 写的核心，tcc 编译 3.8 秒出 10.5 MB 的 `imp.exe`，不依赖 Python；
> - 同机实测：hello 45 ms（CPython 266 ms），fib(25) 182 ms（CPython 301 ms），100 万次 while 累加 1920 ms（CPython 598 ms，这项我慢 3.2 倍，认）；
> - 浏览器里能直接跑：`everett131113.github.io/Impor/playground/live.html`；
> - 最想说的一件事：AI 生成的代码不可信。所以做了审计层，报错不是一句话，而是"错在哪行 / 为什么 / 怎么改 / 依据"四个字段，宿主读 JSON 就能决定放行还是退回：`/Impor/playground/audit.html`。
>
> 代码 Apache-2.0，随便 fork，但名字和图标保留（`TRADEMARK.md`）。
> 核心：github.com/Everett131113/impor-core ｜ 全量源码：github.com/Everett131113/impor-source
> 想听的不是鼓励，是"你在第 3 行就劝退"这种具体反馈。

---

## 四、草稿 B：Show HN

> **Show HN: Impor – a 45 ms-startup language with an audit layer for AI-written code**
>
> I'm 13 and built this myself over the last months. Impor is a small language with a C99 core (no Python at runtime), bytecode-free tree-walking VM, and a strict error contract: every failure returns `level/code/line/message/why/fix/doc`, so a host or an agent can decide whether to accept the code.
>
> Numbers from one machine, same script shapes, medians: hello 45 ms vs CPython 266 ms; fib(25) 182 ms vs 301 ms; 1M-iteration while loop 1920 ms vs 598 ms (we lose this one, 3.2×).
>
> Runs in the browser (no install): https://everett131113.github.io/Impor/playground/live.html
> Audit demo: https://everett131113.github.io/Impor/playground/audit.html
> Core: https://github.com/Everett131113/impor-core (Apache-2.0, trademark reserved)
>
> Happy to hear where it breaks first.

---

## 五、草稿 C：r/ProgrammingLanguages

角度换成"设计取舍"，那边讨厌营销、喜欢实现细节：

> **Impor: indentation-based, Chinese-first diagnostics, and an error contract designed for code-generating agents**
>
> 三个取舍，欢迎拍：
> 1. 不用字节码，直接树遍历 + Env 链：换来 45 ms 启动和 8 秒干净构建，代价是循环比 CPython 慢 3.2 倍（实测）。下一步做局部变量槽位化。
> 2. 错误不是字符串，是七字段结构体（code/line/message/why/fix/doc），因为调用方越来越可能是 agent 而不是人。
> 3. 标识符和字符串原生支持中文，但关键字保持英文，避免中文输入法状态下打不出代码。
>
> 源码与实测数字都公开，想被指出"这些取舍在第 N 个用例就崩了"。

---

## 六、发布前检查表（十项，缺一项就别发）

- [ ] 首页 200，导航能看到「审计」和「基准」
- [ ] `/bench.html` 的数字与最新一次实测一致（重跑再发，不要用旧数）
- [ ] `audit.html` 六个示例都能点出报告
- [ ] `install.ps1` 在一台干净机器上跑通（至少本地新开一个终端验证）
- [ ] release v5.17.2 的 zip 能下、`LICENSE`/`TRADEMARK.md` 在包里
- [ ] 三个仓库 README 第一屏能看懂"这是什么"
- [ ] `impor-source` 的 `PUBLISH-SCOPE.md` 与实际一致
- [ ] 截图 3 张：在线运行器、审计报告、基准表
- [ ] 帖子里的每个数字都能在页面上找到出处
- [ ] 准备好回答"这不就是又一个玩具语言"——用数字和取舍答，不用情绪答

---

## 七、节奏

1. 先 V2EX。发完 24 小时内只做一件事：逐条回帖，把每条批评记进 `feedback.md`。
2. 48 小时后发 Show HN（美西时间 6:00–8:00 对应北京时间 22:00–24:00）。
3. 一周后发 r/ProgrammingLanguages，标题里带上"请指出它在哪崩"。
4. 每个渠道单独记：来源、阅读、star 增量。两周后只保留带来 star 的那个渠道，重复做。

## 八、绝不做的四件事

1. 不刷 star、不互赞、不群发链接。
2. 不在无关群里贴（会被拉黑，且拉黑是永久的）。
3. 不写"革命性""重新定义"——一次浮夸，后面所有数字都不可信。
4. 不承诺路线图日期。说"下一步做什么"，不说"下个月一定"。

---

## 九、被人问住时的三句答法

- **"这不就是又一个小玩具？"** → "它 8 秒能构建完、45 毫秒能启动，有全套测试 157 项，许可证和商标都写清楚了；玩具不会做商标文件。"
- **"比 Python 快吗？"** → "启动快 5.9 倍，递归快 1.7 倍，循环慢 3.2 倍——基准页上写着，输的那项没藏。"
- **"AI 都能写代码了，要新语言干嘛？"** → "正因为 AI 写代码，才需要一个能把'错在哪、为什么、怎么改'结构化吐出来的执行层；字符串报错喂不回模型。"
