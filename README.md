<picture>
  <source media="(max-width: 600px)" srcset="assets/banner-mobile.svg" />
  <img src="assets/banner.svg" width="100%" alt="starrysea — AI 应用与开发者工具" />
</picture>

做 **AI 应用与开发者工具**，也把技术原理做成可以操作的交互作品。

## 造物手记 · 系列

把「Agent 是怎么干活的」一件件拆开看——**27 册 VOL + 4 部手册 + 4 个番外**，全部零依赖中文单页、可玩可重放：[全系列目录 →](https://starrysea1412.github.io/makers-notebook/)

| 最近五册 | 解剖的标本 |
| --- | --- |
| [VOL.27 把规矩写进仓库](https://starrysea1412.github.io/agent-workguide/) | AGENTS.md 撰写 · 读取路径与作用域 · 字节预算 · 绿红绿验收与模板 |
| [VOL.26 三条分支各自长大](https://starrysea1412.github.io/branch-confluence/) | 真实三线合并走查 · 15 个冲突归属拍板 · diff3 逐行真算 |
| [VOL.25 给模型掐秒表](https://starrysea1412.github.io/token-speedometer/) | token/s 三个口径 · 15,287 行网关日志实算 · 逐 chunk 时间线重放 |
| [VOL.24 把流程接上工具](https://starrysea1412.github.io/vol24-skill-mcp/) | Skill/MCP/CLI 三条路 · 技能加载与工具契约 |
| [VOL.23 别人家的造物：Linger](https://starrysea1412.github.io/vol23-linger/) | 拆一台本地个人 Agent · PolyStrata 专家放置 |

手册部：[相机](https://starrysea1412.github.io/camera-primer/) · [镜头](https://starrysea1412.github.io/lens-primer/) · [网络](https://starrysea1412.github.io/network-primer/) · [K8s](https://starrysea1412.github.io/k8s-primer/)

[GitHub](https://github.com/StarrySea1412) · [Gitee](https://gitee.com/starry-sea-1412)

## 代表项目

- **[Hermes Agent Workbench](https://github.com/StarrySea1412/hermes-agent-workbench)** — 基于 Hermes 的本地 Agent 工作台，整合会话、工具调用与文档操作，为特定受控工具提供审批、取消与超时处理。
- **[Easel · 二次开发](https://github.com/StarrySea1412/Easel)** — 基于 [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel)，个人改动聚焦执行回执、会话状态隔离与网关恢复；保留 Apache-2.0 上游署名。
- **[Hermes Watch](https://github.com/StarrySea1412/hermes-watch)** — 服务器巡检与运维工作台，串联采集、规则、告警、拨测与受控执行，模型可补充诊断说明。
- **[SmartGalleryAI](https://github.com/StarrySea1412/SmartGalleryAI)** — 本地图片管理与 OCR 全文搜索 MVP，包含扫描去重、缩略图生成与分析状态管理。

## 项目与交互作品预览

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/StarrySea1412/hermes-watch"><img src="assets/showcase/hermes-watch.png" width="100%" alt="Hermes Watch 演示模式界面，含示例主机" /></a>
      <b><a href="https://github.com/StarrySea1412/hermes-watch">Hermes Watch</a></b><br />
      <sub>巡检总览、告警与诊断（演示模式界面）</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/StarrySea1412/ai-learning-platform"><img src="assets/showcase/ai-learning.png" width="100%" alt="AI 学习平台交互界面" /></a>
      <b><a href="https://github.com/StarrySea1412/ai-learning-platform">AI 学习平台</a></b><br />
      <sub>用交互演示理解 LLM、Agent、MCP 与 RAG</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/StarrySea1412/container-learning-platform"><img src="assets/showcase/container-learning.png" width="100%" alt="容器学习平台课程与模拟沙盒" /></a>
      <b><a href="https://github.com/StarrySea1412/container-learning-platform">容器学习平台</a></b><br />
      <sub>Docker / Kubernetes 课程与浏览器模拟沙盒</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/StarrySea1412/git-learning-platform"><img src="assets/showcase/git-learning.png" width="100%" alt="Git 学习平台提交图与实战练习" /></a>
      <b><a href="https://github.com/StarrySea1412/git-learning-platform">Git 学习平台</a></b><br />
      <sub>提交图、分支协作与合并冲突练习</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gitee.com/starry-sea-1412/python-learning"><img src="assets/showcase/python-learning.png" width="100%" alt="Python 学习平台代码练习界面" /></a>
      <b><a href="https://gitee.com/starry-sea-1412/python-learning">Python 学习平台</a></b><br />
      <sub>浏览器内课程、代码运行与练习</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://gitee.com/starry-sea-1412/linux-learning-platform"><img src="assets/showcase/linux-learning.png" width="100%" alt="Linux 学习平台命令模拟终端" /></a>
      <b><a href="https://gitee.com/starry-sea-1412/linux-learning-platform">Linux 学习平台</a></b><br />
      <sub>命令学习与文件系统模拟终端</sub>
    </td>
  </tr>
</table>

## Agent 工程笔记

把运行时、记忆、评测和工具设计写成文章，配上可操作的小样。

[运行时](https://github.com/StarrySea1412/agent-kernel) · [记忆](https://github.com/StarrySea1412/agent-memory) · [评测](https://github.com/StarrySea1412/agent-eval) · [工具设计](https://github.com/StarrySea1412/agent-design) · [通信](https://github.com/StarrySea1412/agent-signals) · [技能](https://github.com/StarrySea1412/agent-skillcraft) · [编排](https://github.com/StarrySea1412/agent-orchestrator) · [路由](https://github.com/StarrySea1412/agent-switchboard) · [巡检](https://github.com/StarrySea1412/agent-patrol)

## 更多工具与作品

[ProjectPilot / Seewrok](https://github.com/StarrySea1412/utools-project-pilot)（本地项目与 Git 工作台） · [ClipMaster](https://github.com/StarrySea1412/clipmaster)（桌面剪贴板管理器） · [摄影学习平台](https://gitee.com/starry-sea-1412/photography-learning)（曝光与摄影交互练习） · [山城 8D 城市生成器](https://starrysea1412.github.io/chongqing-citygen-mimo-v2.6-flash/)（Three.js 程序化城市，多模型对照实验）

## 技术栈

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,react,nextjs,python,fastapi,tailwind,docker,git&amp;theme=dark" />
    <img src="https://skillicons.dev/icons?i=ts,react,nextjs,python,fastapi,tailwind,docker,git&amp;theme=light" alt="TypeScript、React、Next.js、Python、FastAPI、Tailwind、Docker、Git" />
  </picture>
</p>

## GitHub 贡献记录

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StarrySea1412/StarrySea1412/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/StarrySea1412/StarrySea1412/output/github-contribution-grid-snake.svg" width="100%" alt="GitHub 贡献蛇动画" />
</picture>

---

关注 AI 应用、前端与桌面工具开发机会。欢迎通过项目 Issue 交流。

<img src="assets/footer.svg" width="100%" alt="From idea to a working tool." />
