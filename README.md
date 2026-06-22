# BlogAgent

A Streamlit-based blog writing app powered by LangGraph and Google Gemini.

## Install


```
pip install -r requiremnts.txt
```

## Setup

Create a `.env` file in the same folder with:

```text
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
```

## Run

Start the frontend UI:

```
streamlit run bwa_frontend.py
```

Then open the browser page Streamlit provides.

## Architecture

### Main Graph Flow

![Main Flow](main_flow.png)

The main LangGraph orchestration:

1. **router** — analyzes topic, decides if research is needed (closed_book/hybrid/open_book mode)
2. **research** — optional; fetches evidence from Tavily if needed
3. **orchestrator** — builds the blog plan with tasks and goals
4. **worker** — writes content sections in parallel
5. **reducer** — merges sections and handles image generation

### Reducer Subgraph

![Reducer Flow](reducer_flow.png)

The nested reducer processes the final content:

1. **merge_content** — combines all section outputs
2. **decide_images** — generates image placement plan
3. **generate_and_place_images** — creates images and embeds them in markdown

## Notes

- `bwa_backend.py` contains the app logic and is imported by `bwa_frontend.py`.
- You do not need to run `bwa_backend.py` separately.
- If you edit `.env`, restart Streamlit so it reloads the variables.
