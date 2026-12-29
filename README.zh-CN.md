<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="CircuitMind.AI：铅笔线条变成电路" width="100%">
</p>

# CircuitMind.AI

[English](./README.md) · **中文**

**从一张手绘草图，到三套可以比较的电路方案。**

上传手绘照片，或用一句话说出想做的东西。CircuitMind 会认出元件，列出参数，给出三套方案，并告诉你哪里接得不对。

<p align="center">
  <img src="./assets/figure-circuit-check-zh.svg" alt="同一块板的前后对比。最初的草图把 USB 5V 直接接到需要 3.3V 的 ESP32，检查报出错误：Voltage mismatch: 5V -> 3.3V；I2C 总线没有上拉电阻，报出警告。加入 5V 转 3.3V 的降压模块和上拉电阻后，问题数为 0。下方是 AI 出方案的四步：理解需求、出三套方案、自我审查、仅在有严重问题时修复。" width="100%">
</p>

图中的两条提示，是真实的检查代码对这块板给出的结果。

**[在线体验](https://circuitmind-ai.vercel.app)** · [3 分钟演示视频](https://youtu.be/M5ABFaKDxiA) · [本地运行](#本地运行)

## 两种检查，各有分工

| | 规则检查 | AI 审查 |
|---|---|---|
| **时机** | 你每连一根线 | AI 出完三套方案之后 |
| **方法** | 固定代码，同样的板得到同样的结果 | 更强的 Gemini 模型读方案，打 0 到 100 分 |
| **能发现** | 电压不符、端口类型不符、总线不符、电源方向反了、I2C 缺上拉 | 缺少的元件、不合理的取舍 |
| **之后** | 在图上标出那根线 | 有严重问题时，再请求一次修复 |

规则写在 [`src/domain/workflow.ts`](src/domain/workflow.ts)，不到一百行判断，容易补充。

## 一个想法怎样变成方案

```mermaid
flowchart LR
  S["草图照片"] --> U["理解需求<br/>Flash"]
  T["一句话"] --> U
  U --> G["三套方案<br/>Flash, JSON schema"]
  G --> V["审查<br/>Pro"]
  V -->|没有严重问题| O["方案对比"]
  V -->|有严重问题| F["修复<br/>Flash"]
  F --> O
```

通常调用三次模型，需要修复时是四次。每套方案都带系统架构图、模块清单和研发流程，可以并排比较成本、工期和风险。

还没有想法时，可以从 8 个参考案例开始，其中有 Arduino、STM32、ESP32、汽车电子和医疗设备。

## 本地运行

```bash
git clone https://github.com/MavCui/CircuitMind.AI.git
cd CircuitMind.AI
pnpm install
pnpm dev
```

AI 功能需要你自己的 Gemini 密钥：在 [Google AI Studio](https://aistudio.google.com/) 创建，然后粘贴到 **Settings → AI Compute Config**，点击 **Test Connection**。在线版也是同样的步骤。

项目和密钥都存在你的浏览器里，请求由浏览器直接发给 Google。请不要在公用电脑上保存密钥。

<details>
<summary><strong>代码在哪里</strong></summary>

| 路径 | 内容 |
|---|---|
| `src/lib/gemini.ts` | 模型调用与四步流程 |
| `src/domain/workflow.ts` | 规则检查 |
| `src/domain/moduleCatalog.ts` | 模块库：电源、主控、传感器、接口 |
| `src/components/CircuitSketchAnalyzer.tsx` | 手绘识别 |
| `src/components/ArchitectureGraph/` | 架构图 |
| `src/pages/p-circuit_cases/` | 参考案例 |
| `src/locales/` | 中英文界面 |

React 19, TypeScript, Vite 7, Tailwind CSS, React Flow.

</details>

## 它不能替你做的事

CircuitMind 用来学习、比较和起步。它给出的是系统级方案，不是可以直接投产的原理图或 PCB。AI 审查也会漏掉问题，修复后的方案不会再审一遍。动手焊接之前，请对照数据手册核实每个数值。

为 [Google DeepMind Gemini 3 Hackathon](https://gemini3.devpost.com/) 而作。欢迎提交 issue 和 PR。

[MIT](./LICENSE)
