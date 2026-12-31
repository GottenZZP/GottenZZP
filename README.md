<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="GottenZZP，B 站「算法魔法师」：AI Agent、开发者工具、动画讲 AI" />
</p>

<p align="center">
  <a href="https://space.bilibili.com/3546972082408260">B 站 · 算法魔法师</a>
  &nbsp;·&nbsp;
  <a href="https://blog.csdn.net/SPAN_ZP">CSDN 博客</a>
</p>

你好，我是 GottenZZP，也是 B 站的「算法魔法师」。我主要做 AI Agent 和开发者工具，也用动画视频讲大模型和深度学习。

*I build AI agents and developer tools, and make animated explainers in Chinese about LLMs and deep learning.*

## 代表项目

### [续写 Xuxie](https://github.com/GottenZZP/obs_ai_autocompletion)

面向中文笔记的 Obsidian AI 续写插件：停下输入，光标后出现灰色建议，按 `Tab` 采纳。

<a href="https://github.com/GottenZZP/obs_ai_autocompletion">
  <img src="https://raw.githubusercontent.com/GottenZZP/obs_ai_autocompletion/master/assets/demo.gif" width="100%" alt="演示：输入半句话后出现灰色续写建议，用快捷键切换候选，按 Tab 采纳" />
</a>

- 支持本地 Ollama、DeepSeek，以及其他 OpenAI-compatible 接口。
- 可以续写句尾，也可以补全句子中间；能一次生成多个候选来回切换。
- 输入法选词时不触发；继续打字会取消旧请求，过期的结果不会显示。

`TypeScript` · `CodeMirror 6` · `Obsidian API` &nbsp;|&nbsp; [下载最新版](https://github.com/GottenZZP/obs_ai_autocompletion/releases/latest) · [安装说明](https://github.com/GottenZZP/obs_ai_autocompletion#安装)

### AI 荒岛生存（开发中，暂未开源）

8 个由大模型驱动的居民在一座荒岛上生存、社交，并记住发生过的事。

<img src="./assets/ai-survival-island.png" width="60%" alt="AI 荒岛生存的岛屿俯视图：中央是营地，周围是树林、水塘和岩地" />

- **模型只决定“想做什么”**：居民根据看到的环境、记忆和人际关系提出意图。
- **引擎决定“能不能做”**：寻路、资源、时间和结果都由确定性模拟计算，模型不能凭空改变世界。
- **便于排查**：不接大模型、用规则角色运行时，固定随机种子就能重跑出同样的过程。

`Godot` · `C#` · `Gemini / DeepSeek` &nbsp;|&nbsp; 最初是 TypeScript + Phaser 3 网页版，上图为网页版画面。

### 小工具

- [zsh_history_autosave](https://github.com/GottenZZP/zsh_history_autosave)：自动备份和恢复 Zsh 历史记录，支持 macOS 和 Linux。

## 视频

| 主题 | 可以从这几期看起 |
| --- | --- |
| 大模型技术迭代史 | [激活函数](https://www.bilibili.com/video/BV1yGMc6aEU6) · [位置编码](https://www.bilibili.com/video/BV113Kp6RECF) · [损失函数](https://www.bilibili.com/video/BV1Zmy6zBETk) · [优化器](https://www.bilibili.com/video/BV1BByszbEwV) |
| 注意力机制 | [注意力机制入门](https://www.bilibili.com/video/BV1jT1jBQE8j) · [MHA、MQA、GQA 的区别](https://www.bilibili.com/video/BV1xVwezbEZj) |
| AI 智能体 | [6 分钟看懂 MCP](https://www.bilibili.com/video/BV1nexCzMERn) |

视频配套代码：

- [simple_llm](https://github.com/GottenZZP/simple_llm)：用不到 150 行 PyTorch 代码，从零训练一个 Transformer 语言模型，适合初学者。
