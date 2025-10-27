# ResumeFlow: AI-Powered Resume Generation System

An intelligent resume generation system that uses Large Language Models (LLMs) to automatically create personalized, job-aligned resumes and cover letters.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## 🎯 Overview

ResumeFlow is an automated system that streamlines the job application process by:

- **Intelligently matching** your experience to job requirements
- **Automatically generating** tailored resumes and cover letters
- **Supporting multiple LLM providers** (OpenAI, Gemini, Ollama)
- **Providing custom context** for career transitions and role pivots
- **Generating professional LaTeX-based PDF documents**

This project was developed with assistance from LLMs and local models for code generation, testing, and optimization.

## ✨ Features

### Core Capabilities
- **Automated Job Alignment**: Analyzes job postings and tailors your resume accordingly
- **Multi-Provider LLM Support**: Works with OpenAI GPT, Google Gemini, and local Ollama models
- **Intelligent Data Extraction**: Extracts information from PDFs and JSON files
- **Professional Output**: Generates beautifully formatted LaTeX-based resumes
- **Cover Letter Generation**: Creates matching cover letters aligned with job requirements

### Advanced Features
- **Custom Context Instructions**: Guide the AI to emphasize specific skills, technologies, or achievements
- **Session Persistence**: Automatically saves your inputs across multiple generations
- **Real-time Metrics**: Provides similarity scores between your resume, original data, and job description
- **Web Scraping**: Automatically extracts job details from posting URLs
- **Streamlit Web Interface**: User-friendly web application for easy interaction

## 🛠️ Technology Stack

### Backend
- **Python 3.11+**: Core programming language
- **LangChain**: LLM orchestration and prompt management
- **Streamlit**: Web interface framework
- **BeautifulSoup4**: Web scraping for job postings
- **Pypdf2**: PDF parsing and text extraction
- **Scikit-learn**: Similarity metrics and analysis

### LLM Integration
- **OpenAI API**: GPT-3.5, GPT-4 support
- **Google Gemini API**: Gemini Pro support
- **Ollama**: Local model support (Llama, Mistral, etc.)
- **LangChain Core**: Unified LLM interface

### Document Generation
- **LaTeX**: Professional document formatting
- **Jinja2**: Template rendering
- **PDF Generation**: Automated PDF creation

## 📦 Installation

### Prerequisites
- Python 3.11.6 or higher
- LaTeX distribution (for PDF generation)
- LLM API key (OpenAI or Gemini)

### Setup Instructions

1. **Clone the repository**
```bash
git clone <repository-url>
cd ResumeFlow
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**

Using Poetry (recommended):
```bash
pip install poetry
poetry install
```

Or using pip:
```bash
pip install -r resources/requirements.txt
```

4. **Install LaTeX** (for PDF generation)

**Linux:**
```bash
sudo apt-get update
sudo apt-get install texlive-latex-base texlive-fonts-recommended texlive-fonts-extra
```

**macOS:**
```bash
brew install basictex
sudo tlmgr install enumitem fontawesome
```

**Windows:**
Download and install [MiKTeX](https://miktex.org/download)

5. **Set up API keys** (optional, can also enter in UI)
```bash
# For OpenAI
export OPENAI_API_KEY="your-api-key"

# For Gemini
export GEMINI_API_KEY="your-api-key"
```

## 🚀 Usage

### Web Interface (Recommended)

Launch the Streamlit web application:

```bash
streamlit run web_app.py
```

The application will open in your browser at `http://localhost:8501`

**Steps:**
1. Upload your resume (PDF or JSON format)
2. Paste the job description or URL
3. Optionally add custom context instructions
4. Select LLM provider and enter API key
5. Click "Get Resume" or "Get Cover Letter"

### Command Line Interface

**Basic usage:**
```bash
python main.py \
  --url "https://job-posting-url.com" \
  --master_data "path/to/resume.pdf" \
  --api_key "your-api-key" \
  --provider "GPT" \
  --model "gpt-4" \
  --downloads_dir "./output"
```

**With custom context:**
```bash
python main.py \
  --url "https://job-posting-url.com" \
  --master_data "path/to/resume.pdf" \
  --api_key "your-api-key" \
  --provider "GPT" \
  --model "gpt-4" \
  --custom_context "Emphasize AI automation and efficiency improvements"
```

### Custom Context Examples

**Career Transition (Web Dev → AI):**
```
Emphasize how I used AI automation tools (ChatGPT, GitHub Copilot) in each project 
to accelerate development and improve code quality. Highlight efficiency gains 
achieved through AI integration.
```

**Leadership Focus:**
```
Highlight leadership experience, team management, and cross-functional collaboration. 
Emphasize achievements where I led teams and delivered results.
```

**Security Emphasis:**
```
Prioritize security-focused projects and implementations. Highlight experience with 
secure coding practices, vulnerability assessment, and compliance frameworks.
```

## 📁 Project Structure

```
ResumeFlow/
├── zlm/                          # Core package
│   ├── __init__.py               # Main AutoApplyModel class
│   ├── prompts/                  # LLM prompt templates
│   │   ├── resume_prompt.py     # Resume generation prompts
│   │   └── sections_prompt.py   # Section-specific prompts
│   ├── schemas/                  # Data validation schemas
│   │   ├── job_details_schema.py
│   │   └── sections_schemas.py
│   ├── templates/                # LaTeX templates
│   │   ├── resume.cls           # Resume class file
│   │   └── resume.tex.jinja    # Resume template
│   ├── utils/                    # Utility functions
│   │   ├── llm_models.py       # LLM implementations
│   │   ├── data_extraction.py  # PDF/JSON parsing
│   │   ├── latex_ops.py        # LaTeX operations
│   │   ├── metrics.py          # Similarity calculations
│   │   └── utils.py            # Helper functions
│   └── variables.py             # Configuration constants
├── main.py                       # CLI entry point
├── web_app.py                    # Streamlit web interface
├── pyproject.toml                # Project dependencies
└── README.md                     # This file
```

## 🤝 Contributing

Contributions are welcome! This project was developed with the help of LLMs and welcomes:

- Bug fixes and improvements
- New features and enhancements
- Documentation improvements
- Testing and quality assurance

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with assistance from Large Language Models (LLMs) including OpenAI GPT-4, Claude, and local models
- Inspired by the need to streamline and personalize the job application process
- Thanks to the open-source community for the amazing tools and libraries
- LaTeX resume template based on popular "Jake's Resume" template

## 📝 Notes

- **Privacy**: All processing is done locally or through secure API calls. Your data is never stored permanently.
- **API Costs**: Using commercial LLM APIs may incur costs. Monitor your usage.
- **Customization**: Modify prompts in `zlm/prompts/` to customize the output style.
- **LaTeX Template**: Customize the resume layout by editing `zlm/templates/resume.tex.jinja`

---

**Developer**: Elaf Alzoubi

For questions, issues, or contributions, please open an issue or create a pull request.
