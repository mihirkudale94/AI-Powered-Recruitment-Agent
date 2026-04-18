# AI-Powered Recruitment Agent

An intelligent AI-powered resume analysis and interview preparation system built with LangChain, OpenAI, and Streamlit. This agent provides comprehensive resume evaluation, skill assessment, interview question generation, and personalized resume improvement suggestions.

## Features

### 1. **Resume Analysis**
- Upload resumes in PDF or TXT format
- Analyze against predefined role requirements (8+ tech roles) or custom job descriptions
- Semantic skill analysis using OpenAI embeddings and FAISS vector store
- Get an overall match score based on explicit resume content
- Identify strengths and improvement areas
- Detailed weakness analysis with specific suggestions for each missing skill

### 2. **Resume Q&A**
- Ask natural language questions about uploaded resumes
- Powered by RAG (Retrieval Augmented Generation) using LangChain
- Get contextual answers based on actual resume content

### 3. **Interview Question Generation**
- Generate personalized interview questions based on resume and skills
- Multiple question types: Technical, Behavioral, Coding, System Design
- Adjustable difficulty levels: Easy, Medium, Hard
- Questions specifically tailored to candidate's background

### 4. **Resume Improvement Suggestions**
- Get detailed recommendations for resume improvement
- Analysis of weaknesses in skill demonstration
- Before/after examples for better clarity
- Specific actionable suggestions for each improvement area

### 5. **Optimized Resume Generation**
- Generate an AI-improved version of your resume
- Optimized for target role or custom job description
- Incorporates improvement suggestions automatically
- Highlights quantifiable achievements and metrics
- ATS-friendly formatting

## Tech Stack

- **Frontend**: Streamlit - Interactive web interface
- **Backend**: Python 3.11+
- **LLM**: OpenAI GPT-4o
- **Vector Store**: FAISS (Facebook AI Similarity Search)
- **Embeddings**: OpenAI Embeddings
- **RAG Framework**: LangChain
- **PDF Processing**: PyPDF2
- **Concurrency**: ThreadPoolExecutor for parallel skill analysis

## Dependencies

```
streamlit==1.31.0
langchain==0.1.5
langchain-openai==0.0.5
langchain-community==0.0.16
openai==1.11.0
pypdf2==3.0.1
faiss-cpu==1.7.4
pandas==2.1.4
python-dotenv==1.0.0
matplotlib==3.8.2
```

## Installation

### Prerequisites
- Python 3.11 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- Conda (recommended) or pip

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/mihirkudale/AI-Powered-Recruitment-Agent.git
   cd AI-Powered-Recruitment-Agent/recruitemnt_agent
   ```

2. **Create a conda environment**
   ```bash
   conda create -n recruitment_agent python==3.11 -y
   conda activate recruitment_agent
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   - Create or update `.env` file in the `recruitemnt_agent` directory
   - Add your OpenAI API key:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

5. **Run the application**
   ```bash
   streamlit run app.py
   ```
   The app will open in your browser at `http://localhost:8501`

## Usage

### Basic Workflow

1. **Enter OpenAI API Key** (via sidebar)
   - Paste your OpenAI API key in the sidebar input field

2. **Resume Analysis Tab**
   - Select target role from dropdown (AI/ML Engineer, Frontend Engineer, etc.) or upload a custom job description
   - Upload your resume (PDF or TXT format)
   - Click "🔍 Analyze Resume" to start analysis
   - View your overall match score, skill breakdown, strengths, and improvement areas

3. **Resume Q&A Tab**
   - Ask any question about your resume content
   - Get AI-powered answers based on RAG
   - Example questions:
     - "What are my main experiences with Python?"
     - "Do I have Docker experience mentioned?"
     - "What projects have I worked on?"

4. **Interview Questions Tab**
   - Select question types (Technical, Behavioral, Coding, System Design)
   - Choose difficulty level
   - Specify number of questions
   - Get personalized interview prep questions

5. **Resume Improvement Tab**
   - Select improvement areas from available options
   - Specify target role
   - Get detailed suggestions with before/after examples

6. **Improved Resume Tab**
   - Generate an optimized version of your resume
   - Select target role or paste job description
   - Optionally highlight specific skills
   - Download the improved resume

## Supported Roles

The system includes pre-configured skill requirements for:
- AI/ML Engineer
- Frontend Engineer
- Backend Engineer
- Data Engineer
- DevOps Engineer
- Full Stack Developer
- Product Manager
- Data Scientist

## Project Structure

```
recruitemnt_agent/
├── app.py                 # Streamlit application entry point
├── agents.py             # ResumeAnalysisAgent class with all core logic
├── ui.py                 # UI components and layout functions
├── requirements.txt      # Python dependencies
├── .env                  # Environment variables (API keys)
└── deploysteps.pdf       # Deployment documentation
```

## Core Components

### ResumeAnalysisAgent (agents.py)

The main agent class that handles:

- **Text Extraction**: PDF and TXT file parsing
- **Vector Store Creation**: FAISS-based document indexing with OpenAI embeddings
- **Skill Analysis**: Semantic scoring of skills against requirements
- **Weakness Detection**: Identifying gaps and providing improvement suggestions
- **Interview Question Generation**: Creating personalized interview prep material
- **Resume Optimization**: Generating improved resume versions

Key Methods:
```python
analyze_resume(resume_file, role_requirements=None, custom_jd=None)
# Analyze resume against role or custom job description

ask_question(question)
# Ask RAG-based questions about the resume

generate_interview_questions(question_types, difficulty, num_questions)
# Generate personalized interview questions

improve_resume(improvement_areas, target_role)
# Get improvement suggestions for specific areas

get_improved_resume(target_role, highlight_skills)
# Generate optimized resume version
```

## Configuration

### Skill Scoring
- Scores range from 0-10 for each skill
- Missing skills are those with a score <= 5
- Overall score is calculated as percentage of maximum possible score
- Default cutoff score for selection: 75%

### Customization Options
- Adjust cutoff score when initializing agent: `ResumeAnalysisAgent(api_key=key, cutoff_score=80)`
- Modify ROLE_REQUIREMENTS dictionary in app.py for different role definitions
- Customize improvement areas and interview question types in ui.py

## API Requirements

The application uses OpenAI's GPT-4o model. Ensure you have:
- Valid OpenAI API key
- Sufficient API credits/usage limits
- Network connectivity for API calls

## Performance Considerations

- Resume analysis typically takes 1-2 minutes depending on resume length
- Interview question generation uses parallel processing (max 5 workers)
- Vector embeddings are cached per session
- Consider API rate limits for batch processing

## Troubleshooting

### Common Issues

**Issue**: "Please enter your OpenAI API Key in the sidebar"
- **Solution**: Verify your API key is correctly set in the sidebar

**Issue**: Resume upload fails
- **Solution**: Ensure file is PDF or TXT format, not corrupted

**Issue**: Analysis takes too long
- **Solution**: Resume may be too long. Try truncating non-essential content.

**Issue**: "Error extracting skills from job description"
- **Solution**: Ensure job description is well-formatted and contains clear skill requirements

## Limitations

- Requires OpenAI API key with GPT-4o access
- Analysis quality depends on resume clarity and formatting
- Skill extraction is AI-based and may not catch all implicit skills
- Embedded PDF text extraction may fail on image-based PDFs
- Interview questions are generated based on resume content and role requirements

## Future Enhancements

- Multi-language support
- Enhanced PDF parsing for image-based resumes
- Alternative LLM providers (Claude, Gemini)
- Batch resume processing
- Export analysis reports as PDF
- Resume ATS optimization scoring
- Interview question explanation and answer guidance

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

This project is open source and available under the MIT License.

## Disclaimer

This tool is designed to assist in resume review and interview preparation. The analysis and suggestions are AI-generated and should be reviewed by human recruiters or career professionals for critical hiring decisions.

## Contact & Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.

---

**Built with ❤️ using LangChain, OpenAI, and Streamlit**
