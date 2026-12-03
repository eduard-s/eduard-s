# Hi, I am Eduard 👋

**Software development · Applied AI · Science**

I work on AI tools and software systems. My interests include model training, agents, and software design.

In my free time, I explore liquid crystals and molecular self-assembly.

- **Website:** [https://esmirnov.ai](https://esmirnov.ai/)
- **Email:** [eduard@esmirnov.ai](mailto:eduard@esmirnov.ai)
- **NematicLab:** [https://nematiclab.com](https://nematiclab.com/)

## Public repositories

| Repository | What it does |
| --- | --- |
| [TinyTask](https://github.com/eduard-s/tiny-task) | Train local text classifiers and route uncertain requests to review. Measure accepted accuracy, coverage, and unknown acceptance with TF-IDF or SetFit. Python. |
| [Nematic game](https://github.com/eduard-s/nematic-game) | Explore liquid crystals, material structures, ions, fields, and local brushes. TypeScript. [Demo](https://esmirnov.ai/nematic-game/) · [@esmirnov.ai/nematic-game on npm](https://www.npmjs.com/package/@esmirnov.ai/nematic-game). |
| [DNA damage lab](https://github.com/eduard-s/dna-mutation-explorer) | Explore UV, X-rays, heat, electric fields, and oxidants. Add antioxidants, filters, and repair. TypeScript. [Demo](https://esmirnov.ai/dna-mutation-explorer/) · [@esmirnov.ai/dna-mutation-explorer on npm](https://www.npmjs.com/package/@esmirnov.ai/dna-mutation-explorer). |
| [Sperm Lab](https://github.com/eduard-s/sperm-lab) | Explore sperm movement, anatomy, and DNA with 12 independent factors. TypeScript. [Demo](https://esmirnov.ai/sperm-lab/) · [@esmirnov.ai/sperm-lab on npm](https://www.npmjs.com/package/@esmirnov.ai/sperm-lab). |
| [Cancer Lab](https://github.com/eduard-s/cancer-lab) | Compare exposure histories across eight cancer types and measure changes in tumor volume from three scans. TypeScript. [Demo](https://esmirnov.ai/cancer-lab/) · [@esmirnov.ai/cancer-lab on npm](https://www.npmjs.com/package/@esmirnov.ai/cancer-lab). |
| [Migraine Lab](https://github.com/eduard-s/migraine-lab) | Follow a simulated migraine in 2D from visual aura to nerve signaling. Compare drug binding and pain recovery across three runs on one clock. TypeScript. [Demo](https://esmirnov.ai/migraine-lab/) · [@esmirnov.ai/migraine-lab on npm](https://www.npmjs.com/package/@esmirnov.ai/migraine-lab). |
| [Cell Stress Lab](https://github.com/eduard-s/cell-stress-lab) | Apply stress to a model cell and watch it repair DNA and refold proteins. Choose responses to help it recover in a rescue challenge. TypeScript. [Demo](https://esmirnov.ai/cell-stress-lab/) · [@esmirnov.ai/cell-stress-lab on npm](https://www.npmjs.com/package/@esmirnov.ai/cell-stress-lab). |
| [TableProof](https://github.com/eduard-s/table-proof) | Find suspected errors in extracted PDF tables with source evidence, HTML reports, and optional local vision models. Python. |
| [ToolBoundary](https://github.com/eduard-s/tool-boundary) | Find changes to AI tool arguments, results, and errors across MCP and agent framework boundaries. Python and Node.js. |
| [Agent Stress Lab](https://github.com/eduard-s/agent-stress-lab) | Run fault and regression tests against existing agents. Grade observed state after tool errors, input attacks, and worker crashes. Python. [PyPI](https://pypi.org/project/agent-stress-lab/). |
| [Workflow engine: Python services](https://github.com/eduard-s/event-driven-workflow-orchestration-engine) | Runs parallel JSON workflows with an API, orchestrator, workers, PostgreSQL, and Redis Streams. |
| [Workflow engine: Go monolith](https://github.com/eduard-s/event-driven-workflow-orchestration-engine-monolith) | Runs durable JSON workflows in one Go app with PostgreSQL, retries, and recovery. |
| [Workflow engine: LangGraph monolith](https://github.com/eduard-s/event-driven-workflow-orchestration-engine-monolith-langgraph) | Runs JSON workflows with FastAPI and LangGraph. PostgreSQL stores state and checkpoints. |
| [Skills](https://github.com/eduard-s/skills) | Reusable Markdown skills for science research and controlled LLM experiments. Check everyday science evidence or test what changes a model's answer. |

## Use TinyTask

[Python on PyPI](https://pypi.org/project/tiny-task-py/) · [Support inbox demo](https://github.com/eduard-s/tiny-task#try-the-support-inbox) · [Comparison with Prompt2Model and SetFit](https://github.com/eduard-s/tiny-task/blob/main/docs/COMPARISON.md) · [MVP plan](https://github.com/eduard-s/tiny-task/blob/main/docs/MVP_PLAN.md)

TinyTask is an alpha Python library. It trains a classifier for a stable label set and routes uncertain requests to review. Its acceptance report helps examine a local candidate before deployment.

Use Python 3.11 or later in a virtual environment. Install the package, then run the offline demo.

```sh
python -m pip install tiny-task-py
tiny-task demo --output tiny-task-demo
tiny-task predict --model tiny-task-demo/model --text "Please cancel my subscription"
```

Open `tiny-task-demo/index.html` to examine the report. The demo trains, exports, and loads a local model without an API key or model download.

The package also accepts a CSV inbox with `id` and `text` columns.

```sh
tiny-task predict --model tiny-task-demo/model --input inbox.csv --output predictions.jsonl
```

Use a new output path for each run. The small demo reports `needs_data` because its test set cannot support release approval.

For the optional SetFit backend, install the neural dependencies:

```sh
python -m pip install 'tiny-task-py[neural]'
```

The Python import is `tiny_task`. Read the [training instructions](https://github.com/eduard-s/tiny-task#train-your-task) for your own label set and data.

The science packages use the `@esmirnov.ai` npm scope.

## Use Nematic game

[Open the lab](https://esmirnov.ai/nematic-game/) · [npm package](https://www.npmjs.com/package/@esmirnov.ai/nematic-game) · [Read the component API](https://github.com/eduard-s/nematic-game/blob/main/docs/API.md)

Nematic game supplies a reusable React component and a standalone demo.
Explore Liquid, Nematic, and Solid structures with ions, fields, and local brushes.
The magnetic field controls show all three planes and highlight the active one.
The model uses relative scales for play and explanation.

On desktop, the field uses about 52% of the component width.
The controls appear beside the field.
On narrow screens, the controls appear below it.

Install the component in a React app.

```sh
npm install https://github.com/eduard-s/nematic-game/releases/download/v0.3.5/esmirnov.ai-nematic-game-0.3.5.tgz
```

Import the component and its stylesheet.

```tsx
import { NematicLab } from "@esmirnov.ai/nematic-game";
import "@esmirnov.ai/nematic-game/styles.css";

<NematicLab
  initialMaterial={{ heat: 0.15, density: 0.65 }}
  theme={{ sample: "#172D42", rodHigh: "#91DCE5" }}
/>
```

The component supplies defaults for the other settings.
Reset sample restores the initial configuration.
Use `@esmirnov.ai/nematic-game/core` for the engine and canvas renderer without React.
You can change the source to add your own tools and visual effects.

## Use DNA damage lab

[Open the lab](https://esmirnov.ai/dna-mutation-explorer/) · [npm package](https://www.npmjs.com/package/@esmirnov.ai/dna-mutation-explorer) · [Read the component API](https://github.com/eduard-s/dna-mutation-explorer/blob/main/docs/API.md)

Expose flexible DNA to UV, X-rays, heat, electric fields, or oxidants.
Add antioxidants, filters, shields, and repair.
The atomic view shows electron excitation, ionization, and bond changes.
Choose a species directly, or open the detailed explorer to choose a challenge, edit type, or amino acid.
The model uses illustrative settings. It does not predict physical doses or health effects.

Install the package in a React app.

```sh
npm install https://github.com/eduard-s/dna-mutation-explorer/releases/download/v0.4.6/esmirnov.ai-dna-mutation-explorer-0.4.6.tgz
```

Import the component and its stylesheet.

```tsx
import { DnaDamageLab } from "@esmirnov.ai/dna-mutation-explorer/react";
import "@esmirnov.ai/dna-mutation-explorer/styles.css";

<DnaDamageLab />
```

The package also supplies a TypeScript engine without React.
All sequence data stays in the browser.

## Use Sperm Lab

[Open the lab](https://esmirnov.ai/sperm-lab/) · [npm package](https://www.npmjs.com/package/@esmirnov.ai/sperm-lab) · [Read the component API](https://github.com/eduard-s/sperm-lab/blob/main/docs/API.md)

Change 12 factors in one live sample.
Inspect heads, tails, midpieces, DNA, and movement.
The model uses synthetic cells.
Its illustrative settings do not predict personal fertility.

Install the package in a React app.

```sh
npm install @esmirnov.ai/sperm-lab@0.4.5
```

Import the component and its stylesheet.

```tsx
import { SpermLab } from "@esmirnov.ai/sperm-lab";
import "@esmirnov.ai/sperm-lab/styles.css";

<SpermLab initialFactors={{ smoking: 0.5, heat: 0.3 }} />
```

The component runs in the browser without a backend.
Use `@esmirnov.ai/sperm-lab/core` for the simulation without React.

## Use Cancer Lab

[Open the lab](https://esmirnov.ai/cancer-lab/) · [Model guide and sources](https://esmirnov.ai/packages/cancer-lab/docs/MODEL.md)

Cancer Lab compares exposure histories for eight cancer types with 20 factors. Each factor has its own unit and change date.

For example, select **Lung** to compare indoor radon in Bq/m³ with outdoor fine particles in µg/m³. Set the current and planned values for both factors. Move the tissue clock to see how much exposure each plan adds.

To examine tumor growth, enter the volumes from three scans and the time between scans. The lab calculates how the measured growth rate changed.

Install the package in a React app.

```sh
npm install @esmirnov.ai/cancer-lab@0.3.1
```

## Use ToolBoundary

[Python on PyPI](https://pypi.org/project/tool-boundary-py/) · [Node.js on npm](https://www.npmjs.com/package/@esmirnov.ai/tool-boundary) · [Examples and explanation](https://esmirnov.ai/blog/tool-boundary/)

ToolBoundary compares what a tool parser expects with what a framework delivers to a handler or client. Use it to check input defaults, structured results, and error messages.

For Python 3.11 or later, install the MCP adapter in a virtual environment.

```sh
python -m pip install 'tool-boundary-py[mcp-v1]'
```

Save this as `check_tool.py`. It checks that the default `limit: 10` reaches a test handler and that its result reaches the MCP client.

```python
import asyncio

from pydantic import BaseModel
from tool_boundary import probe_mcp_tool, report_to_json


class Input(BaseModel):
    limit: int = 10


def count(limit: int = 10) -> dict[str, int]:
    return {"count": limit}


def register(server, handler):
    server.tool()(handler)


report = asyncio.run(probe_mcp_tool(
    case_id="python.default",
    tool_name="count",
    arguments={},
    reference=Input.model_validate,
    register=register,
    stub_handler=count,
    expected_structured={"count": 10},
))
print(report_to_json(report))
```

Run `python check_tool.py`. The JSON report includes an `outcome` and the expected and observed values. This example should return `pass`; a mismatch returns `fail` with the field path. `unsupported` and `harness_error` mean the check could not complete.

Use a stub handler when adapting the example to your own tool registration. The probe runs locally and needs no API key.

For Node.js 22 or later, install the package and the MCP adapter dependencies.

```sh
npm install @esmirnov.ai/tool-boundary @modelcontextprotocol/sdk zod
```

Follow the [MCP Node.js example](https://github.com/eduard-s/tool-boundary/blob/main/packages/typescript/examples/mcp-output.mjs) to check structured output. The [WorkflowAgent example](https://github.com/eduard-s/tool-boundary/blob/main/packages/typescript/examples/workflow-input.mjs) checks parser defaults and transforms through a separate adapter.

## Use TableProof

[Python on PyPI](https://pypi.org/project/table-proof-py/) · [Regression example](https://github.com/eduard-s/table-proof#try-the-real-regression-case) · [Benchmark evidence](https://github.com/eduard-s/table-proof/blob/main/benchmarks/README.md)

TableProof is an alpha Python library that finds suspected errors in extracted PDF tables. It compares cell text and row or column positions with the original PDF regions.

Use Python 3.11 or later in a virtual environment. Install the package, then audit a digital PDF and its Docling JSON export.

```sh
python -m pip install table-proof-py
table-proof source.pdf docling-export.json --html report.html --json report.json
```

`source.pdf` is the original PDF. `docling-export.json` must contain the extracted table cells and their source coordinates. Open `report.html` to inspect findings beside source evidence, or use `report.json` in your own workflow.

You can also run an audit from Python.

```python
import json
from pathlib import Path

from table_proof import audit_tables

document = json.loads(Path("docling-export.json").read_text())
report = audit_tables("source.pdf", document)
print(report.status)
report.export_json("report.json")
report.export_html("report.html", source_pdf="source.pdf")
```

The CLI returns `0` for `no_findings`, `1` for suspected errors (`review`), `3` for missing or ambiguous evidence (`uncertain`), and `2` for an execution error. `no_findings` means the selected checks found no error; it does not prove semantic accuracy.

To try it with supplied files, follow the [recorded regression case](https://github.com/eduard-s/table-proof#try-the-real-regression-case). The affected fixture reports two swapped row labels and exits with code `1`; the fixed control exits with code `0`.

## Use Agent Stress Lab

[Python on PyPI](https://pypi.org/project/agent-stress-lab/) · [Target protocol](https://github.com/eduard-s/agent-stress-lab/blob/main/docs/harness-protocol.md) · [Refund fixture](https://github.com/eduard-s/agent-stress-lab/tree/main/examples/refund)

Agent Stress Lab calls an agent that you supply. It inserts input and tool faults, kills a worker after a tool effect, and records the final state. An independent auditor can report safety findings. The CLI writes JSON, HTML, and JUnit reports. It needs no web server or OpenAI key.

Install the package in a Python 3.12 or newer environment.

```sh
python -m pip install agent-stress-lab
asl --help
```

Get the repository to run its fixture suite.

```sh
git clone https://github.com/eduard-s/agent-stress-lab.git
cd agent-stress-lab
asl run --target examples/refund/target.toml \
  --suite examples/refund/suite.yaml --output refund.json \
  --html refund.html --junit refund.xml
```

The fixture has fixed rules. It covers approval, denial, false approval, and crash recovery. Its results show how the harness works. They do not measure a model.

## Use AI skills

[Science Research](https://github.com/eduard-s/skills/tree/main/skills/science-research) checks everyday science questions, with evidence notes and a separate report of personal experiences.

[LLM Counterfactual Lab](https://github.com/eduard-s/skills/tree/main/skills/llm-counterfactual-lab) designs controlled experiments for evidence use, rule transfer, and LLM judge bias. Change decisive evidence and irrelevant cues independently, then score correct answer changes and stability together.

```sh
git clone --depth 1 https://github.com/eduard-s/skills.git ai-skills
```

Add the complete individual skill folder, including `references/`, to your assistant's supported skills location. Both skills are static Markdown. The [LLM Counterfactual Lab README](https://github.com/eduard-s/skills/blob/main/skills/llm-counterfactual-lab/README.md) explains its use and limits.

Example request:

```text
Use llm-counterfactual-lab.
Design a small experiment to test whether my document assistant follows
the supplied evidence. Include changed-evidence and missing-evidence cases.
I do not have a target model interface here.
```

The skill can design a protocol or analyze supplied responses without a model API. Its six-call worked example is unrun, and its response patterns are synthetic. Native imports and live target-model execution have not been tested for this skill.
