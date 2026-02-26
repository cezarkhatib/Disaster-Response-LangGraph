# Multi-Agent Disaster Response System (LangGraph)

A multi-agent system built with **LangGraph** for simulating disaster response
coordination. The system features real-time data ingestion, structured output,
conditional routing, scipy-based resource optimisation, an LLM-powered
multi-agent command chat, a Streamlit dashboard, and comprehensive evaluation
metrics.

---

## Architecture

```
                              ┌──────────────────────┐
                              │    collect_data       │  Agent 1: Data Collection
                              │  (USGS live / sim)    │  & Detection
                              └──────────┬───────────┘
                                         │
                              ┌──────────▼───────────┐
                              │  allocate_resources   │  Agent 2: Resource Allocation
                              │  (SOM + scipy LP)     │  (Structured Output Mode)
                              └──────────┬───────────┘
                                         │
                               ┌─────────┴─────────┐
                               │  severity_router   │  Conditional Edge
                               └─────────┬─────────┘
                        ┌────────────────┐ ┌────────────────┐
                        │ severity >= 7  │ │  severity < 7  │
                        └───────┬────────┘ └───────┬────────┘
                     ┌──────────▼──────────┐       │
                     │     escalate        │       │
                     │  (Agent 2b)         │       │
                     └──────────┬──────────┘       │
                                └───────┬──────────┘
                              ┌─────────▼─────────┐
                              │      decide        │  Agent 3: Decision-Making
                              │  & Communication   │
                              └─────────┬─────────┘
                              ┌─────────▼─────────┐
                              │  realtime_update   │  Agent 4: Re-evaluation
                              └─────────┬─────────┘
                              ┌─────────▼─────────┐
                              │     evaluate       │  Evaluation Agent
                              └─────────┬─────────┘
                                        │
                                       END
```

### Agents

| # | Agent | Role |
|---|-------|------|
| 1 | **Data Collection** | Gathers disaster data from USGS live API or built-in simulations |
| 2 | **Resource Allocation** | Allocates teams & supplies via rule-based SOM **+** scipy LP optimiser |
| 2b | **Escalation** | Mobilises international relief for critical events (conditional edge, severity >= 7) |
| 3 | **Decision-Making** | Synthesises decisions and generates a status report |
| 4 | **Real-Time Update** | Simulates evolving conditions; re-evaluates severity |
| -- | **Evaluation** | Computes performance metrics (latency, efficiency, escalation effectiveness) |

### Key Features

| Enhancement | Description |
|---|---|
| **1. Advanced Reporting** | `ReportGenerator` produces a full breakdown: event summary, allocations, escalation chain, action timeline, metrics |
| **2. Live API** | `DataCollectionAgent.fetch_live_data()` pulls real-time earthquake data from the USGS GeoJSON feed |
| **3. Dashboard** | Interactive Streamlit app with Plotly charts: severity gauge, resource bar chart, state-flow explorer, checkpoint diff |
| **4. Validated Input** | Interactive CLI mode with type checking, range validation, and guided prompts |
| **5. Optimisation** | `scipy.optimize.linprog` minimises total resource cost subject to severity-scaled demand constraints |
| **6. Evaluation** | Per-node timing, resource-efficiency %, escalation-effectiveness rating, decision count |
| **7. State Manager** | `EnhancedMemorySaver` with full checkpoint history, undo/redo, and human-readable diff |
| **8. Real-Time Updates** | `RealTimeUpdateAgent` simulates evolving severity and triggers status changes |
| **9. Test Suite** | 25+ unit tests covering every agent, conditional routing, edge cases (zero/max values), and end-to-end runs |
| **10. Documentation** | This README with architecture diagram, setup guide, usage examples, and project structure |
| **11. LLM Agent Dialogue** | All 6 agents generate conversational reasoning with an OpenAI model (fallbacks to deterministic text if key is missing) |

---

## Setup

### Prerequisites

- Python 3.10 or higher
- pip

### Installation

```bash
# Clone / download the project
cd Langraph

# Create and activate a virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

# Install all dependencies
pip install -r requirements.txt
```

### LLM Configuration (Required for model-generated chat)

This project uses Groq's OpenAI-compatible API endpoint [Groq](https://groq.com/).
Set your Groq API key:

```bash
# Windows PowerShell
$env:GROQ_API_KEY="your-groq-key"

# macOS/Linux
export GROQ_API_KEY="your-groq-key"
```

Optional model flag:


export DISASTER_ENABLE_LLM="1"
```bash
# Groq OpenAI-compatible endpoint
export DISASTER_LLM_BASE_URL="https://api.groq.com/openai/v1"

# Example Groq model (default in this project)
export DISASTER_LLM_MODEL="llama-3.3-70b-versatile"
```

Note: the project now runs in **strict LLM mode** for agent chat. If
`GROQ_API_KEY` is missing or invalid, simulation run will fail instead of
falling back to deterministic text.

---

## Usage

### CLI

```bash
# Random simulated disaster
python main.py

# Interactive mode (guided input with validation)
python main.py --interactive

# Run a specific named scenario
python main.py --scenario severe
python main.py --scenario mild
python main.py --scenario catastrophic

# Run ALL built-in scenarios
python main.py --scenario all

# Fetch real-time earthquake data from USGS
python main.py --live

# Include a detailed end-of-run report
python main.py --scenario severe --report

# Enable debug logging
python main.py --scenario all --report --verbose
```

**Available scenarios:** `mild`, `moderate`, `severe`, `catastrophic`,
`earthquake_critical`, `flood_warning`, `minor_tremor_safe`

### Streamlit Dashboard

```bash
streamlit run dashboard.py
```

Opens a browser-based dashboard where you can:
- Set disaster parameters via sliders and dropdowns
- Run simulations and inspect state transitions node-by-node
- Watch the **Command Channel** where all agents explain their reasoning
- View a severity gauge and optimised resource allocation bar chart
- Read the full generated report
- Navigate checkpoint history with undo/redo

### Test Suite

```bash
python -m unittest tests -v
```

Runs 25+ tests covering all agents, conditional routing, optimisation,
evaluation metrics, state management, and end-to-end scenario runs.

---

## Project Structure

```
Langraph/
├── state.py            Pydantic state models (DisasterResponseState, ResourceAllocationOutput, ActionRecord, EvaluationMetrics)
├── agents.py           Agent implementations (DataCollection, ResourceAllocation, Escalation, DecisionMaking, RealTimeUpdate)
├── graph.py            LangGraph StateGraph with conditional edges, node timing, and MemorySaver
├── evaluation.py       EvaluationAgent – performance metrics (latency, efficiency, escalation effectiveness)
├── report.py           ReportGenerator – advanced end-of-run reporting
├── state_manager.py    EnhancedMemorySaver – checkpoint history, undo/redo, diff
├── dashboard.py        Streamlit + Plotly interactive dashboard
├── main.py             CLI entry point (interactive, scenario, live, report modes)
├── tests.py            Comprehensive test suite (unittest)
├── requirements.txt    Python dependencies
└── README.md           This file
```

---

## How It Works

### 1. Data Flows Between Agents

The `DisasterResponseState` Pydantic model is the single source of truth.
Each agent node reads the current state, performs its task, and returns a
partial dict that LangGraph merges back into the state.

### 2. Decisions Are Made Dynamically

`DataCollectionAgent` computes a **severity score** (0-10) from magnitude
and affected population.  This score drives all downstream behaviour:
resource tier, escalation routing, and decision text.

### 3. Conditional Edge

After `allocate_resources`, `severity_router()` inspects
`state.severity_score`.  If >= 7.0 the workflow routes through the
**escalation** node before reaching the decision agent; otherwise it goes
directly to `decide`.

### 4. State Persistence

LangGraph's `MemorySaver` checkpoints the state after every node.
`EnhancedMemorySaver` adds application-level undo/redo and a
human-readable diff between any two checkpoints.

---

## Common Use Cases

| Use Case | Command |
|---|---|
| Simulate a random disaster | `python main.py` |
| Enter your own disaster data | `python main.py -i` |
| Test how the system handles a severe earthquake | `python main.py -s severe -r` |
| Run every scenario and compare reports | `python main.py -s all -r` |
| Use live USGS data | `python main.py --live` |
| Launch the visual dashboard | `streamlit run dashboard.py` |
| Run all unit tests | `python -m unittest tests -v` |
"# Disaster-Response-LangGraph" 
"# Disaster-Response-LangGraph" 
"# Disaster-Response-LangGraph" 
