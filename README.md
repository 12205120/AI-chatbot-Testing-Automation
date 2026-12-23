# AI Chatbot Testing Automation

<p>
  <img src="https://img.shields.io/badge/Python-0B1221?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-0B1221?style=flat-square&logo=pandas&logoColor=38BDF8" alt="Pandas" />
  <img src="https://img.shields.io/badge/Jupyter-0B1221?style=flat-square&logo=jupyter&logoColor=F97316" alt="Jupyter Notebook" />
  <img src="https://img.shields.io/badge/QA%20Automation-0B1221?style=flat-square&logo=pytest&logoColor=8B5CF6" alt="QA Automation" />
</p>

## Project Overview

A lightweight **Jupyter Notebook QA automation prototype** (`QA_tools.ipynb`) that executes scripted keyword-assertion test cases against a simulated chatbot endpoint (`chatbot_api`), records pass/fail results with timestamps in a Pandas DataFrame, and exports structured CSV test and bug reports.

## Problem Statement

Validating conversational dialogue flows manually is repetitive and error-prone. This prototype demonstrates an automated regression check structure that verifies expected intent keywords across core user prompts and fallback handling.

## Key Features

- **Simulated Chatbot Handler**: `chatbot_api(user_message)` returns predefined responses for common intents (`hi`, `what is your name`, `bye`, `thanks`, `help`) and a fallback response for unrecognized inputs.
- **Structured Test Runner**: Executes 6 automated test cases checking case-insensitive expected-keyword matching.
- **Reporting Exports**: Builds a timestamped results DataFrame and saves `chatbot_test_report.csv` (and `bug_log.csv` when failures occur).

## Tech Stack

- Python (`json`, `re`, `random`, `datetime`)
- Pandas
- Jupyter Notebook

## Project Structure

```text
AI-chatbot-Testing-Automation/
├── QA_tools.ipynb    # Automated chatbot QA test script & saved run output
└── README.md
```

## Recorded Test Run Output (`QA_tools.ipynb`)

| Test ID | Input | Status |
| :---: | :--- | :---: |
| 1 | `hi` | PASS |
| 2 | `what is your name` | PASS |
| 3 | `bye` | PASS |
| 4 | `help` | PASS |
| 5 | `thanks` | PASS |
| 6 | `xyz` *(fallback check)* | PASS |

**Summary from saved notebook output:** `6/6 Passed, 0 Failed`

## Installation & Execution

```bash
git clone https://github.com/12205120/AI-chatbot-Testing-Automation.git
cd AI-chatbot-Testing-Automation
pip install pandas jupyter
jupyter notebook QA_tools.ipynb
```

## Limitations & Future Improvements

- **Mock Endpoint Only**: Tests run against a local dictionary-based mock function (`chatbot_api`), not a live HTTP or LLM API.
- **Keyword Matching**: Substring keyword checks are basic; future iterations should support semantic similarity, multi-turn conversation state, latency assertions, and toxicity/safety checks.
- **Test Framework**: Migrate the runner into `pytest` with parametrised YAML/JSON test suites and GitHub Actions CI.

## Author

**Shaik Rameez** — [GitHub @12205120](https://github.com/12205120)
