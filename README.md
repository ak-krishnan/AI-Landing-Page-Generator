# 🌐 Landing Page Generator

An AI-powered system that generates complete landing pages from a concept description. Multiple agents research, design, and code a fully functional landing page with HTML/CSS.

## ✨ Features

- Full landing page generation from text descriptions
- Research agent for competitor analysis
- Design agent for layout planning
- Code generation with HTML/CSS
- Template-based output
- Web scraping and search tools

## 📋 Prerequisites

- **Python** 3.10 or higher (recommended: 3.10–3.12)
- **UV** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/)) — or use `pip`
- API keys as listed below

## 🚀 Installation

1. **Clone or download** this project:
   ```bash
   git clone <repo-url>
   cd landing_page_generator
   ```

2. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

3. **Set your API keys** in the `.env` file (see Configuration below)

4. **Install dependencies**:
   ```bash
   uv sync
   ```

## ⚙️ Configuration

Create a `.env` file with the following variables:

| Variable | Description |
|----------|-------------|
| `SERPER_API_KEY` | Google Serper API key (https://serper.dev/) |
| `BROWSERLESS_API_KEY` | Browserless API key (https://www.browserless.io/) |
| `OPENAI_API_KEY` | Your OpenAI API key |

## ▶️ Usage

Run the project:
```bash
uv run python src/main.py
```

## 📁 Project Structure

```
landing_page_generator/
├── .env.example          # Environment variables template
├── .gitignore            # Git ignore rules
├── pyproject.toml        # Dependencies and project config
├── README.md             # This file
└── src/
    ├── main.py           # Entry point
    ├── agents.py         # Agent definitions
    ├── tasks.py          # Task definitions
    └── tools/            # Custom tools for web scraping
```

## 🔍 How It Works

1. **Input**: User describes the landing page concept
2. **Research**: Agents analyze competitors and best practices
3. **Design**: Layout and content structure is planned
4. **Code**: HTML/CSS landing page is generated
5. **Output**: A complete, ready-to-deploy landing page

## 🤖 Model

This project uses **GPT-4o / OpenAI** by default. You can modify the model in the configuration files.

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `uv sync` to install dependencies |
| API key errors | Check your `.env` file has valid API keys |
| Rate limiting | Add delays or switch to a different model |
| Python version error | Use Python 3.10–3.12 |
| `uv` not found | Install UV: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

## 📄 License

This project is released under the MIT License.

---

*Built with [CrewAI](https://github.com/crewAIInc/crewAI) — Platform for Multi AI Agents Systems*
