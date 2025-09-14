# AI News Curator - Personal News Intelligence Agent

A CrewAI-powered multi-agent system that automatically curates and summarizes AI news tailored to your research interests and professional focus.

## Project Statement

**Why I Built This Agent**

As an AI researcher and practitioner, I'm constantly overwhelmed by the sheer volume of AI news and developments flooding the internet daily. It's impossible to manually track all sources while maintaining focus on what truly matters for my work. This agent solves that problem by:

- **Automating Discovery**: Scrapes multiple trusted AI news sources simultaneously
- **Intelligent Filtering**: Uses my specific research interests to surface only relevant content
- **Time-Saving Summarization**: Delivers concise, actionable insights instead of raw information dumps
- **Personalized Intelligence**: Represents my persona and expertise in agentic web, multimodality, multi-agent systems, and AI ventures

The goal is to stay current with AI developments while maintaining focus on signal over noise.

## 🚀 Key Features

- **Multi-Agent Architecture**: Specialized agents for scraping, analysis, and summarization
- **Intelligent Filtering**: AI-powered relevance scoring based on user-defined interests
- **Multi-Source Scraping**: Simultaneous processing of multiple news sources
- **Structured Output**: Professional markdown reports with executive summaries
- **Easy Configuration**: JSON-based configuration for sources and interests
- **Robust Error Handling**: Graceful fallbacks and comprehensive error management

## Quick Start

### 1. Installation

```bash
git clone <repository-url>
cd ai-news-agent
pip install -r requirements.txt
```

### 2. Model Setup

**Option A: Ollama (Recommended)**
```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull the model
ollama pull llama3.1:8b

# Run with Ollama
MODEL=ollama/llama3.1:8b python src/ai_news_agent/main.py
```

**Option B: Groq (Alternative)**
```bash
# Set API key
export GROQ_API_KEY="your-groq-api-key"

# Run with Groq
MODEL=groq/llama-3.1-8b-instant python src/ai_news_agent/main.py
```

### 3. Configuration

Edit `config.json` to customize your news sources and interests. The file contains your current settings and can be modified directly:

```json
{
  "news_sources": [
    "https://huggingface.co/blog",
    "https://deepmind.google/discover/blog/"
  ],
  "max_articles_per_site": 3,
  "interests": [
    "agentic web",
    "multimodality", 
    "multi-agent systems",
    "AI ventures"
  ],
  "curator_name": "Your Name's AI News Curator"
}
```

## Repository Structure

```
ai-news-agent/
├── src/ai_news_agent/
│   ├── crew.py              # Multi-agent workflow orchestration
│   ├── main.py              # Entry point and execution
│   ├── config_parser.py     # Configuration management
│   └── tools/
│       ├── web_scraper_tool.py    # Web scraping functionality
│       └── file_writer_tool.py    # File output management
├── outputs/                 # Generated summaries
├── assets/                  # Documentation images
├── config.json             # User configuration
├── requirements.txt        # Python dependencies
├── install.sh              # Automated installation script
├── run.sh                  # Quick execution script
└── README.md
```

### Key Files

- **`crew.py`**: Defines the multi-agent system with News Scraper, Analyzer, and Summary Writer agents
- **`config.json`**: Centralized configuration for news sources, interests, and output preferences
- **`web_scraper_tool.py`**: Robust web scraping with content extraction and error handling
- **`file_writer_tool.py`**: Manages markdown output generation
- **`main.py`**: Orchestrates the entire workflow execution

### Supported Functionality

- **Multi-Source Scraping**: Simultaneous scraping from multiple news sources
- **Content Filtering**: AI-powered relevance scoring based on user interests
- **Structured Summarization**: Professional markdown reports with executive summaries
- **Configurable Workflow**: Easy customization of sources, interests, and output format
- **Error Handling**: Robust error management and fallback mechanisms

## Example Workflow

### 1. System Initialization
The agent loads configuration and initializes the multi-agent crew with specialized roles.

![System Start](assets/start.png)
*Agent initialization showing configuration loading and crew setup*

### 2. Web Scraping Phase
The News Scraper agent systematically scrapes each configured news source, extracting article content and metadata.

![Web Scraping 1](assets/web_scrape1.png)
*First scraping task extracting articles from Hugging Face blog*

![Web Scraping 2](assets/web_scrape2.png)
*Second scraping task processing DeepMind blog content*

### 3. Analysis Phase
The News Analyzer agent processes all scraped content, filtering and scoring articles based on relevance to your interests.

![Analysis Start](assets/start_analysis.png)
*Analysis task initialization with context from scraping results*

![Analysis Output](assets/analysis_output.png)
*Filtered and scored articles with relevance ratings*

### 4. Summary Generation
The Summary Writer agent creates a comprehensive markdown report with executive summary, key articles, and insights.

![Final Summary](assets/final_summary.png)
*Generated markdown summary with structured content*

![Final Output](assets/final_summary_output.png)
*Complete AI news summary saved to outputs directory*

## Expected Output

The system generates a professional markdown report (`outputs/ai_news_summary.md`) containing:

- **Executive Summary**: High-level overview of key AI developments
- **Key Articles**: Curated list with titles, sources, URLs, descriptions, and relevance explanations
- **Insights**: Analysis of trends and implications for your research focus
- **Structured Format**: Clean markdown ready for sharing or further processing

## Technical Architecture

### Agents
1. **News Scraper**: Web scraping specialist using WebScraperTool
2. **News Analyzer**: Content filtering and relevance scoring
3. **Summary Writer**: Markdown report generation and file output

### Workflow
1. **Scraping Phase**: Multiple parallel scraping tasks for each news source
2. **Analysis Phase**: Combined filtering and scoring of all scraped content
3. **Summary Phase**: Professional markdown report generation

### Tools
- **WebScraperTool**: Robust web scraping with content extraction
- **FileWriterTool**: Markdown file generation and management

## Performance & Specifications

### Performance Metrics
- **Processing Time**: ~2-3 minutes for 2 sources, 3 articles each
- **Memory Usage**: Optimized for 8B model efficiency
- **Success Rate**: Robust error handling with fallback mechanisms

### Requirements
- Python 3.8+
- CrewAI framework
- Ollama (recommended) or Groq API access
- Internet connection for web scraping

### Dependencies
- `crewai>=0.28.0`
- `requests>=2.31.0`
- `beautifulsoup4>=4.12.0`
- `lxml>=4.9.0`
- `litellm>=1.0.0`

## Customization

### Adding News Sources
Edit `config.json` and add URLs to the `news_sources` array.

### Modifying Research Interests
Update the `interests` array in `config.json` to match your focus areas.

### Adjusting Article Limits
Change `max_articles_per_site` to control the volume of content processed.

## Development Notes

### Key Design Decisions
1. **Multi-Agent Architecture**: Specialized agents for better performance
2. **JSON Configuration**: Easy customization without code changes
3. **Robust Error Handling**: Graceful degradation and fallbacks
4. **Modular Design**: Easy to extend and maintain

### Performance Optimizations
1. **Tool Call Efficiency**: Explicit instructions to prevent loops
2. **Memory Management**: Optimized for 8B model constraints
3. **Error Recovery**: Comprehensive fallback mechanisms
4. **Content Limiting**: 500-word content extraction for efficiency

## License

MIT License - Feel free to adapt for your own AI news curation needs.

---

**Built with ❤️ for the AI research community**