# AI Research Agent: Free, Local, Multi-Agent Research Assistant

Give it one research question. It plans searches, reads web pages, extracts facts, writes a structured report, reviews its own draft, and exports a Word file. It runs entirely on free and open tools.

> Built for the HeyLearn webinar **"Build Your First AI Agent: From Idea to a Working Project"** (12 Dec 2026).

## What it does

1. **Plan:** the model writes 3 search queries for your question.
2. **Research:** it searches the web, scrapes the pages in parallel and extracts tagged facts. This runs for up to **3 rounds**.
3. **Gap check:** the model decides whether the notes are enough. If not, it goes back and researches again.
4. **Analyse:** it finds patterns and gaps in the notes.
5. **Write:** it writes a structured report.
6. **Review:** a reviewer step returns `PASS` or `REVISE`. On `REVISE`, it sends instructions back, the report is redrafted, and it is reviewed again.
7. **Export:** it builds a formatted Word (`.docx`) report with a references list.

## Workflow diagram

```
Plan -> Research -> Gap check -> Analyse -> Write -> Review -> Export
            ^          |                       ^        |
            |__________|                       |________|
        gaps found: research again      needs revision: rewrite
```

## Who decides what

| The model (Qwen3 8B) decides | The code (Python) decides |
|---|---|
| What to search for | Maximum number of research rounds (3) |
| Whether it has enough information | Maximum number of revisions |
| Whether the report passes review and how to redraft it | The fixed order of the steps |

This is a **fixed workflow with a few AI-decided loops**, not a fully autonomous agent. The model does not choose its own tools.

## Tech stack

| Tool | Role |
|---|---|
| **Qwen3 8B** | The open model that does all the reasoning and writing |
| **Ollama** | Runs open models locally (context window set to 16,384 tokens) |
| **LangGraph** | Builds the workflow as a graph of steps with shared state, loops and routing |
| **LangChain** | Connects the model to the workflow |
| **ddgs (DuckDuckGo)** | Free web search, no API key needed |
| **trafilatura, BeautifulSoup, lxml** | Turn web pages into clean article text |
| **python-docx** | Creates the Word report |
| **Gradio** | Web interface with live status |
| **Kaggle notebook (2x Tesla T4 GPUs)** | Free hardware to run the model |

## Getting started

1. Open or upload the notebook on Kaggle 
2. Turn on a GPU accelerator (`Settings > Accelerator > GPU T4 x2`).
3. Run the cells in order. They install the dependencies, start Ollama, pull Qwen3 8B, and launch the Gradio app.
4. Open the Gradio link, enter your research question, and watch the live status.
5. Download the generated `.docx` report.

## Project structure

```
[repo-name]/
├── Research Assistant Agent-Final.ipynb   # the full project
├── README.md
```

## Known limitations

- Search is hard-wired to DuckDuckGo. The model never picks its own tools.
- The flow is fixed, so the model cannot change the order of steps.
- Results depend on what search returns and which pages can be scraped.

## What to try next

- Swap in a stronger model, or a provider's built-in web search tool (Claude, OpenAI and Gemini all offer one). You trade free local running and predictable cost for better models and less code.
- Let the model choose between several tools.
- Add a rubric the reviewer must check against.

## License

`[MIT / your choice]`
