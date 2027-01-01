# ResearchMind — Multi-Agent AI Research System

A multi-agent AI research pipeline that takes any topic, searches the web for recent information, scrapes a relevant source for deeper context, drafts a structured research report, and critiques the final output with a score and actionable feedback.

Built with **LangChain**, **Google Gemini**, **Tavily Search**, **BeautifulSoup**, and **Streamlit** (with a **CLI** runner included).

---

## Screenshots

### Pipeline Interface
![ResearchMind pipeline interface showing topic input and completed 4-stage pipeline](result_1.png)

### Generated Research Report
![ResearchMind output showing expandable raw agent results and the rendered final research report](result_2.png)

---

## How It Works

```mermaid
flowchart LR
    A[User Topic] --> B["01 Search Agent (Tavily)"]
    B --> C["02 Reader Agent (BeautifulSoup)"]
    C --> D["03 Writer Chain (Gemini)"]
    D --> E["04 Critic Chain (Gemini)"]
    E --> F[Report and Critique Score]
```

| Stage | Component | Role |
| :--- | :--- | :--- |
| **01** | `build_search_agent()` in [`agents.py`](agents.py) | Uses the `web_search` tool (Tavily, top 5 results with titles, URLs, and snippets) to gather recent information on the topic. |
| **02** | `build_reader_agent()` in [`agents.py`](agents.py) | Picks the most relevant URL from the search results and uses `scrape_url` (Requests + BeautifulSoup) to extract clean text for deeper reading. |
| **03** | `writer_chain` in [`agents.py`](agents.py) | Combines search results and scraped content into a structured report with **Introduction**, **Key Findings** (at least 3 points), **Conclusion**, and **Sources**. |
| **04** | `critic_chain` in [`agents.py`](agents.py) | Reviews the report and outputs a **Score (X/10)**, **Strengths**, **Areas to Improve**, and a **One-line verdict**. |

Both agents and both chains share the `ChatGoogleGenerativeAI` model configured as `gemini-3.5-flash-lite` in [`agents.py`](agents.py).

---

## Features

- **Two Ways to Run**:
  - **Web App (`app.py`)**: Dark-themed Streamlit interface (*ResearchMind*) with pipeline step cards, expandable raw Search/Reader outputs, natively rendered Markdown reports, a `.md` download button, and critic feedback panel.
  - **CLI (`pipeline.py`)**: Terminal workflow that prompts for a topic and prints each stage with `rich`.
- **Modular Tools (`tools.py`)**: Clean `@tool` wrappers around Tavily search and BeautifulSoup HTML scraping.
- **Structured Output & Review**: Every report includes sources and goes through an automated critical evaluation pass.

---

## Project Structure

```text
Multi-Agent AI Research System/
├── app.py              # Streamlit web UI (ResearchMind)
├── pipeline.py         # CLI entry point for running the 4-stage pipeline
├── agents.py           # Gemini LLM setup, Search/Reader agents, Writer/Critic chains
├── tools.py            # LangChain tools: web_search (Tavily) and scrape_url (BeautifulSoup)
├── requirements.txt    # Python dependencies
├── result_1.png        # Screenshot of the Streamlit pipeline UI
├── result_2.png        # Screenshot of a generated report
├── .gitignore          # Git ignore rules (secrets, venv, cache, etc.)
└── README.md           # Project documentation
```

---

## Prerequisites

- **Python** 3.10+
- **Google Gemini API Key** (`GOOGLE_API_KEY`) — for `ChatGoogleGenerativeAI`
- **Tavily API Key** (`TAVILY_API_KEY`) — for web search

---

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Create and activate a virtual environment**

   On Windows (PowerShell):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS / Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   pip install streamlit
   ```
   > **Note:** `streamlit` is required to run `app.py` and is not currently listed in `requirements.txt`.

4. **Configure environment variables**

   Create a `.env` file in the project root (already excluded by `.gitignore`):
   ```env
   GOOGLE_API_KEY=your_google_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

---

## Usage

### Run the Web App (Streamlit)
```bash
streamlit run app.py
```
Enter any research topic, click **Run Research Pipeline**, inspect the expandable raw search/scraped outputs if desired, read the final report and critic review, and download the report as Markdown (`.md`).

### Run from the Command Line
```bash
python pipeline.py
```
Enter a research topic when prompted. Each stage's output is printed sequentially in the terminal.

---

## Configuration & Notes

- **Model**: Change the Gemini model name in [`agents.py`](agents.py) (`ChatGoogleGenerativeAI(model="gemini-3.5-flash-lite")`).
- **Search depth**: Adjust `max_results=5` and snippet length (`300` chars) in `web_search` inside [`tools.py`](tools.py).
- **Scraping limits**: `scrape_url` removes `<script>`, `<style>`, `<nav>`, and `<footer>` tags, uses an 8-second timeout, and returns up to `3,000` characters of text.
- **Reader context**: Only the first `800` characters of the Search Agent's output are forwarded to the Reader Agent when selecting a URL to scrape (in both `app.py` and `pipeline.py`).
- **Scraping caveat**: JavaScript-rendered sites or pages that block basic HTTP requests may fail or return limited text in `scrape_url`.
- **UI progress**: Step cards in `app.py` update after the full pipeline completes rather than streaming step-by-step.
