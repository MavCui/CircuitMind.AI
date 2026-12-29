<p align="center">
  <img src="./assets/readme-cover.webp" alt="CircuitMind.AI: a pencil line turning into a circuit" width="100%">
</p>

# CircuitMind.AI

**English** · [中文](./README.zh-CN.md)

**From a napkin sketch to three circuit designs you can compare.**

Upload a photo of a hand-drawn circuit, or describe the device in one sentence. CircuitMind reads the parts, works out the limits, proposes three designs, and tells you where the wiring is wrong.

<p align="center">
  <img src="./assets/figure-circuit-check.svg" alt="One board before and after. The first sketch feeds USB 5 V straight into an ESP32 that needs 3.3 V, and the check reports an error: Voltage mismatch: 5V -> 3.3V. The I2C bus has no pull-up resistors, which is a warning. After adding a 5 V to 3.3 V buck module and a pull-up, there are 0 issues. Below, the four steps when AI drafts a design: read the brief, draft three, review, and repair only if critical." width="100%">
</p>

Both messages in the figure are what the checker returns for this exact board.

**[Try it live](https://circuitmind-ai.vercel.app)** · [3-minute video](https://youtu.be/M5ABFaKDxiA) · [Run it locally](#run-it-locally)

## Two checks, two jobs

| | Rule check | AI review |
|---|---|---|
| **When** | Every time you draw a wire | After AI drafts the three designs |
| **How** | Plain code; the same board always gives the same answer | A stronger Gemini model reads the designs and scores them 0 to 100 |
| **Finds** | Voltage, port and bus mismatches, reversed power, missing I2C pull-ups | Missing parts and questionable trade-offs |
| **Then** | Marks the wire on the diagram | Asks for one repair if something is critical |

The rules live in [`src/domain/workflow.ts`](src/domain/workflow.ts), a short file that is easy to extend.

## How an idea becomes a design

```mermaid
flowchart LR
  S["Sketch photo"] --> U["Read the brief<br/>Flash"]
  T["One sentence"] --> U
  U --> G["Three designs<br/>Flash, JSON schema"]
  G --> V["Review<br/>Pro"]
  V -->|nothing critical| O["Compare"]
  V -->|critical issue| F["Repair<br/>Flash"]
  F --> O
```

That is three model calls, or four when a repair is needed. Each design comes with an architecture diagram, a module list and an R&D plan, so you can compare cost, time and risk side by side.

No idea yet? Start from one of eight reference cases, including Arduino, STM32, ESP32, automotive and medical boards.

## Run it locally

```bash
git clone https://github.com/MavCui/CircuitMind.AI.git
cd CircuitMind.AI
pnpm install
pnpm dev
```

AI features need your own Gemini key: create one in [Google AI Studio](https://aistudio.google.com/), paste it into **Settings → AI Compute Config**, and click **Test Connection**. The live site works the same way.

Projects and the key stay in your browser, and requests go straight from it to Google. Avoid saving a key on a shared computer.

<details>
<summary><strong>Where things are</strong></summary>

| Path | What it holds |
|---|---|
| `src/lib/gemini.ts` | Model calls and the four-step flow |
| `src/domain/workflow.ts` | The rule check |
| `src/domain/moduleCatalog.ts` | Module library: power, controllers, sensors, interfaces |
| `src/components/CircuitSketchAnalyzer.tsx` | Sketch recognition |
| `src/components/ArchitectureGraph/` | Architecture diagrams |
| `src/pages/p-circuit_cases/` | Reference cases |
| `src/locales/` | English and Chinese interface |

React 19, TypeScript, Vite 7, Tailwind CSS, React Flow.

</details>

## What it does not replace

CircuitMind is for learning, comparing and getting started. It produces system-level designs, not a schematic or PCB ready for manufacture. The AI review can miss things, and a repaired design is not reviewed again. Check every value against the datasheet before you solder.

Built for the [Google DeepMind Gemini 3 Hackathon](https://gemini3.devpost.com/). Issues and pull requests are welcome.

[MIT](./LICENSE)
