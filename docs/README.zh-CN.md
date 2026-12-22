# Multi-Harness Hub for Orca（简体中文完整指南 · v2.8.10）

[**← 返回中英双语主页 (README.md)**](../README.md) · [**VS Code 姊妹扩展仓库**](https://github.com/La5zY/multi-harness-hub)

![Multi-Harness Hub 封面](../assets/cover.png)

## 一、产品定位：在 Orca 原生骨架上“自然生长”的三厂协同中枢

**Multi-Harness Hub for Orca** 是专为多模型重度开发者打造的原生级空间工作台插件（`manifestVersion: 2` · `trusted-worker`）。它遵循**“尊重 Orca 原生三栏骨架与功能、注入 Obsidian Prism 光学审美与跨厂协同大脑”**的设计哲学：

- **绝不破坏原厂签名**：对 `/Applications/Orca.app` 保持 **0 字节改动**；
- **绝不绑架单一 IDE**：内置独立单文件 Node 运行时与 **42 工具 `harness-hub` MCP 服务**，即使完全关闭或卸载 VS Code 也能在 Orca 内 100% 独立满血运行；与 VS Code 同开时通过 `~/.multi-harness-hub/` 毫秒级共享项目拓扑、任务看板与记忆；
- **0ms 免重启热插拔**：在 Orca 插件管理中关闭本插件时，瞬间恢复 100% 原生 Orca 界面，与切换主题一样丝滑。

---

## 二、直观对比：解决了开发者的哪些真实痛点？

| 真实研发痛点 | Multi-Harness Hub 的工程级解法 |
| :--- | :--- |
| **跨厂对话割裂、上下文断层**：Antigravity 写了一半想换 Codex 查 Bug 或让 Claude 改架构，只能手动复制粘贴。 | **同会话原地跨厂接续 + `SHARED_MEMORY.md` 自动同步**：在当前聊天框左下角一键切厂商/模型原地续聊，决策自动沉淀为三端共享记忆。 |
| **GPT / Codex 账号模型报错无回复**：写死未授权模型名导致 ChatGPT 登录态报错 `model is not supported`，改配置甚至把原生聊天也搞挂。 | **动态识别 `~/.codex/models_cache.json` 授权模型**：自动匹配账号真实可用模型（如 `GPT-6-Luna` 等），自动修复异常 `config.toml`，遇到模型拒绝时自动降级无损重试。 |
| **聊天记录与实时思维链不同步**：外部窗口新发了消息，或旧测试消息时间戳错乱钉死在底部，看不到实时思考步骤。 | **单调因果时间戳归并 + 亚秒级 SSE 签名对账**：原生日志与原地消息严格按因果时间穿插，底部实时流式展开最新 **思考过程（CoT）** 与可点击工具徽标。 |
| **左侧会话堆砌、内部子代理刷屏**：几十条 `Unknown location` 后台子代理把真正重要的项目对话淹没。 | **项目 → 工作树 → 对话三级共生树**：1:1 同步 Orca 原生项目图标，自动折叠子代理噪音，选中行仅以紧凑纯白微光文件夹图标直达右栏可折叠会话文件抽屉。 |
| **非代码产物无法对比前后变化**：改了 PPT、Word、Excel、PDF 或方案文档，普通 Git Diff 只能显示二进制无法阅读。 | **纯 Node 全格式语义 Diff 引擎**：支持 `.pptx`、`.docx`、`.xlsx`、`.pdf`、`.ipynb`、图片与中英文文案的结构化分区与字词级高亮对比。 |

---

## 三、深浅双主题工作台实拍

### 深色模式（Liquid Glass Dark · 暮色石板微网格 + 3D 像素棱镜 + 右栏可视化工作流）
![深色模式三栏工作台](../assets/orca-workbench-dark.png)

### 浅色模式（Liquid Glass Light · 冰川晴空柔雾 + 会话内分屏阅读 + 右栏可折叠对话文件抽屉）
![浅色模式分屏阅读与文件抽屉](../assets/orca-workbench-light.png)

---

## 四、一键安装与快捷键

```sh
orca plugin install https://github.com/La5zY/orca-multi-harness-hub
```
或在 **Orca → 设置 → 插件 → 从 Git 安装** 中填入 `https://github.com/La5zY/orca-multi-harness-hub`。

- `⌥⌘H`：展开/收起右栏 **协同 | 简报** 看板
- `⌥⌘P`：全局模糊搜索项目、跨厂对话与文件
- `⌥⌘B`：0ms 透视切换统一项目树与原生 Orca Bots / 工作树列表
- `Ctrl+``：展开/收起中栏底部系统级/项目级 CLI 终端
