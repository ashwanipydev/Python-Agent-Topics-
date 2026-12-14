# Python for Agentic AI

Practical, topic-wise Python notebooks to prepare an intermediate Python learner for agentic AI, LangChain, LangGraph, and LLM application development. The course is taught in Hinglish, uses Python, avoids API keys, and builds four standard-library-first projects before introducing any agent framework.

## Learning roadmap

1. **Python fundamentals** — values, control flow, functions, lambdas, comprehensions.
2. **Data structures** — lists, tuples, dictionaries, and sets for messages, state, and registries.
3. **Object-oriented design** — classes, inheritance, encapsulation, polymorphism, and composition.
4. **Reliability and persistence** — exceptions, modules, files, JSON, environments, and dependencies.
5. **Integration and concurrency** — HTTP, requests, API boundaries, async/await, asyncio, and concurrent tools.
6. **Advanced Python** — type hints, Pydantic validation, and decorators.
7. **Projects** — state manager, validated custom tools, async executor, and a deterministic mini agent.

Each notebook follows the same eight-part teaching format: objectives, Hinglish concept explanation, runnable syntax/examples, agentic-AI applications, common mistakes, 21 practice questions (7 per difficulty), two assignments, and revision/interview/self-check material. Coding prompts are followed by empty cells for your work.

## Folder structure

```text
python-for-agentic-ai/
├── README.md
├── requirements.txt
├── .gitignore
├── 01-python-fundamentals/       # 5 notebooks
├── 02-python-data-structures/    # 4 notebooks
├── 03-object-oriented-programming/ # 5 notebooks
├── 04-python-error-handling/     # 1 notebook
├── 05-modules-files/             # 3 notebooks
├── 06-python-environment/        # 2 notebooks
├── 07-api-programming/           # 3 notebooks
├── 08-asynchronous-python/       # 3 notebooks
├── 09-advanced-python/           # 3 notebooks
└── 10-agentic-python-projects/   # 4 notebooks
```

## Installation

Use Python 3.11 or later. Open a terminal in this directory.

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, use `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` and select that interpreter in VS Code.

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Linux users can use the macOS commands with `python3`.

## VS Code and Jupyter setup

1. Install the **Python** and **Jupyter** extensions in VS Code.
2. Open this `python-for-agentic-ai` folder.
3. Run **Python: Select Interpreter** and choose `.venv` (`.venv\Scripts\python.exe` on Windows or `.venv/bin/python` on macOS/Linux).
4. Open a notebook and choose the matching Python kernel in the upper-right kernel picker.
5. Run a cell with **Shift+Enter**; use **Run All** after confirming the correct kernel.

## How to study

- Aim for four hours a day: about 90 minutes of notes/examples, 90 minutes of exercises, 60 minutes of assignments, and 30 minutes of revision.
- Type examples yourself, predict output first, and keep a small `mistakes` log.
- Solve questions in their adjacent empty cells; solutions are intentionally not placed after prompts.
- The API examples are offline and use sample data. No API credentials are required; do not put real secrets in notebooks.
- Complete the Python foundation before moving to LangChain or LangGraph. Those frameworks are intentionally not used in the projects.

## Learning progress checklist

- [ ] Python fundamentals (5 notebooks)
- [ ] Data structures (4 notebooks)
- [ ] Object-oriented programming (5 notebooks)
- [ ] Error handling (1 notebook)
- [ ] Modules, files, and JSON (3 notebooks)
- [ ] Environments and dependencies (2 notebooks)
- [ ] HTTP and API programming (3 notebooks)
- [ ] Async Python (3 notebooks)
- [ ] Type hints, Pydantic, and decorators (3 notebooks)
- [ ] Agent State Manager
- [ ] Custom Tool System
- [ ] Async Tool Executor
- [ ] Mini Agent

## Projects

1. **Agent State Manager** — conversation messages, lifecycle status, tool-call counts, and JSON save/restore.
2. **Custom Tool System** — common tool contract, calculator and text tools, registry/dispatch, Pydantic input validation.
3. **Async Tool Executor** — concurrent tool calls, timeouts, exception capture, and structured per-tool outcomes.
4. **Mini Agent** — deterministic request routing, tool execution, structured response, error handling, and conversation history.

The projects progress from standard Python state and control flow to validated, asynchronous tool execution. Once comfortable, the same contracts can be adapted to LangChain tools or a LangGraph state machine.
