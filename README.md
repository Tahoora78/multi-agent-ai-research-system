# Multi-Agent AI Research System

Enter a research question in the terminal to generate a report and a separate critique. Two LangChain agents search the web with Tavily and read a selected source. A writer then drafts the report, and a critic scores it and suggests improvements. All four stages use OpenAI's `gpt-4o-mini`.

## Getting started

You'll need Python 3.11 or later, an internet connection, and API keys for OpenAI and Tavily. Both services may charge for usage.

### 1. Install dependencies

Run these commands from the project root on macOS or Linux. If you already have a virtual environment, activate it and skip the creation step.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt "langchain>=1.0"
```

The install command sets a higher minimum LangChain version than [requirements.txt](requirements.txt) because the agents use the `create_agent` API.

### 2. Configure API keys

Create or update `.env` next to `pipeline.py`. Replace the placeholders with your own keys.

```dotenv
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Keep your keys out of Git. If `git ls-files .env` prints the filename, run the following command to stop tracking it. Your local copy stays in place, and the existing `.gitignore` rule takes effect.

```bash
git rm --cached -- .env
```

### 3. Run a research query

```bash
python pipeline.py
```

At the `Enter a research topic` prompt, type a question and press Enter. For example, try asking this question.

> What are the main challenges of recycling lithium-ion batteries?

The terminal displays each stage's output. The writer is prompted to include an introduction, at least three key findings, a conclusion, and source URLs. The critic then gives the report a score out of 10, lists strengths and areas for improvement, and offers a one-line verdict.

## How the pipeline works

| Stage | What happens | Output key |
| --- | --- | --- |
| Search | The search agent calls `web_search`. Each Tavily query returns up to five results with titles, URLs, and snippets. | `search_results` |
| Read | The reader receives the first 800 characters of the search agent's response and selects one relevant URL. The `scrape_url` tool extracts up to 3,000 characters of page text. | `scraped_content` |
| Write | The writer combines the search agent's full response with the reader's response to draft the report. | `report` |
| Review | The critic evaluates the report. The pipeline returns the feedback separately and leaves the draft unchanged. | `feedback` |

[agents.py](agents.py) defines the model, agents, and prompts. [tools.py](tools.py) implements web search and text extraction. [pipeline.py](pipeline.py) runs the four stages in order.

## Save the report and feedback from Python

The command-line interface prints results without saving files. The `run_research_pipeline` function also returns a dictionary with the four keys listed above. Run this example from the project root to save the report and critique as Markdown files.

```python
from pathlib import Path
from pipeline import run_research_pipeline

result = run_research_pipeline("Challenges of recycling lithium-ion batteries")
Path("report.md").write_text(result["report"], encoding="utf-8")
Path("feedback.md").write_text(result["feedback"], encoding="utf-8")
```

Running the example again overwrites both files.

## Verify the findings

The reader may miss content that a page loads with JavaScript. The critic sees only the report and does not independently check its sources. Before citing a finding, open the linked source and confirm that it supports the claim.
