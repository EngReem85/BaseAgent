# BaseAgent: Multi-Agent Research System

A research assistant built from five cooperating LLM agents. You give it a question; it plans the research, searches the web, checks the facts, analyzes what it found and writes a report, while tracking every step, tool call and cost.

Built from scratch as the final project of SDAIA's *Building Gen AI Apps* program.

```mermaid
flowchart LR
    Q([Question]) --> P[Planner]
    P --> R[Researcher]
    P --> F[FactChecker]
    R --> A[Analyst]
    F --> A
    A --> W[Writer]
    W --> Rep([Report])
    R -. search_web / read_webpage .-> T[(Tool registry)]
    F -. search_web / read_webpage .-> T
```

Researcher and FactChecker run in parallel. Every step, tool call and cost is traced.

## Features

- **ReAct loop** (`src/agent/base.py`): the agent alternates reasoning and tool calls until it can answer, with a step limit.
- **Five specialized agents** (`src/agent/orchestration.py`, `src/agent/prompts.py`): Planner, Researcher, FactChecker, Analyst and Writer, each with its own prompt, tools and step budget.
- **Tool registry** (`src/tools/registry.py`): register a Python function with a decorator and it becomes an OpenAI-style tool schema automatically.
- **Web tools with guardrails** (`src/tools/search_tool.py`): `search_web` (DuckDuckGo) and `read_webpage`, with URL validation that blocks localhost, private IP ranges and non-HTTP schemes.
- **Loop detection and budget guard** (`src/observability/detectors.py`): stops an agent that repeats the same action, and caps spend per run.
- **Observability** (`src/observability/observe.py`): an `@observe` decorator that records traces in Langfuse format, plus per-run cost tracking.
- **Model-agnostic** via [LiteLLM](https://github.com/BerriAI/litellm): OpenRouter, Groq, Cerebras, OpenAI and more.
- **CLI** (`src/main.py`, Typer): `research`, `compare`, `verify`, `info`, `version`.

## Quick start

Requires Python 3.11+.

```bash
git clone https://github.com/EngReem85/BaseAgent.git
cd BaseAgent
pip install -e .            # or: uv sync
cp .env.example .env        # then add at least one API key
```

Run it:

```bash
python -m src.main research "What are the main uses of AI in healthcare?"
python -m src.main research "Explain RAG" --model groq/llama-3.3-70b-versatile
python -m src.main compare "What is machine learning?" --models groq/llama-3.3-70b-versatile openrouter/free
python -m src.main verify   # runs the full pipeline on several models and prints a report
python -m src.main info     # shows the active configuration and which keys are set
```

## Configuration

Settings are read from `.env` (see `.env.example`):

| Variable | Purpose | Default |
|:---|:---|:---|
| `MODEL_NAME` | Default LiteLLM model | `openrouter/free` |
| `MAX_STEPS` | Max ReAct steps per agent | `10` |
| `LOG_LEVEL` | Logging level | `INFO` |
| `LOG_FORMAT` | `console` or `json` | `console` |
| `OPENROUTER_API_KEY` / `GROQ_API_KEY` / `CEREBRAS_API_KEY` / `OPENAI_API_KEY` | Provider keys (one is enough) | none |

## Project structure

```
src/
├── main.py                 # Typer CLI
├── config.py               # Pydantic settings
├── logger.py               # structlog setup
├── exceptions.py
├── agent/
│   ├── base.py             # BaseAgent: ReAct loop, tool execution, cost tracking
│   ├── orchestration.py    # OrchestratorAgent: 5-agent pipeline
│   └── prompts.py          # system prompts
├── observability/
│   ├── observe.py          # @observe tracing decorator
│   ├── detectors.py        # LoopDetector, BudgetGuard
│   └── metrics.py
└── tools/
    ├── registry.py         # tool registry and schema generation
    └── search_tool.py      # search_web, read_webpage
tests/
└── test_components.py      # registry, loop detector and tracing tests
```

## Tests

```bash
pip install pytest
pytest -q
```

Tests run automatically on every push through GitHub Actions.

## Roadmap

- Retrieval (RAG) over private documents with a vector database
- An evaluation set to score answer quality and fact-checking accuracy
- A FastAPI service and Docker image

## Acknowledgments

Developed as the final project of the [SDAIA](https://sdaia.gov.sa) *Building Gen AI Apps* program. Thanks to SDAIA for the training.

## License

MIT, see [LICENSE](LICENSE).
