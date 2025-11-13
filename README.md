# Investment Memo Generator

An AI-powered investment memo generator that uses LangChain, LangGraph, and multiple data sources to create comprehensive investment memos for companies.

## Features

- **Multi-source Data Retrieval**: Gathers information from:
  - Wikipedia for company background
  - Tavily Web Search for latest financial data
  - arXiv for academic research papers
- **Intelligent Analysis**: Uses Azure OpenAI to analyze financial data and extract key insights
- **Professional Memo Generation**: Creates structured investment memos with:
  - Company Overview
  - Key Financial Highlights
  - Market Trends
  - Risks & Challenges
  - Investment Recommendation

## Architecture

The project uses LangGraph to create a workflow pipeline:

1. **Retriever Node**: Gathers data from multiple sources (Wikipedia, Web Search, ArXiv)
2. **Analyzer Node**: Analyzes the retrieved data and extracts financial insights
3. **Writer Node**: Generates a professional investment memo based on the analysis

## Prerequisites

- Python 3.13+
- Azure OpenAI API credentials
- Tavily API key (for web search)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Priya123nshu/investment_memo_gen.git
cd investment_memo_gen
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the root directory:
```env
AZURE_OPENAI_API_KEY=your_azure_openai_api_key
AZURE_OPENAI_ENDPOINT=your_azure_openai_endpoint
AZURE_OPENAI_DEPLOYMENT_NAME=your_deployment_name
AZURE_OPENAI_API_VERSION=your_api_version
TAVILY_API_KEY=your_tavily_api_key
```

## Usage

### Using the Jupyter Notebook

1. Open `investment_memo_generator.ipynb` in Jupyter
2. Run all cells to set up the environment
3. When prompted, enter a company name
4. The system will generate an investment memo

### Example

```python
# The notebook will prompt for a company name
# Example: "tesla", "apple", "microsoft"
```

## Project Structure

```
investment_memo_gen/
├── investment_memo_generator.ipynb  # Main Jupyter notebook
├── main.py                           # Python entry point
├── requirements.txt                  # Python dependencies
├── pyproject.toml                    # Project configuration
├── README.md                         # This file
└── .gitignore                        # Git ignore rules
```

## Dependencies

- `langchain` - LLM framework
- `langchain-community` - Community integrations
- `langchain-openai` - Azure OpenAI integration
- `langgraph` - Workflow orchestration
- `tavily-python` - Web search API
- `wikipedia` - Wikipedia API wrapper
- `arxiv` - ArXiv API wrapper
- `python-dotenv` - Environment variable management

## Workflow

```
Input: Company Name
    ↓
[Retriever Node]
    ├─→ Wikipedia (Company Background)
    ├─→ Tavily (Financial Data)
    └─→ ArXiv (Research Papers)
    ↓
[Analyzer Node]
    └─→ Financial Analysis & Insights
    ↓
[Writer Node]
    └─→ Investment Memo Generation
    ↓
Output: Professional Investment Memo
```

## Notes

- The system uses Azure OpenAI's GPT-4 model for analysis and memo generation
- Web searches are performed using Tavily API for real-time financial data
- Academic papers are retrieved from arXiv for research context
- All API keys should be kept secure and not committed to version control

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Author

Created by Priya123nshu


