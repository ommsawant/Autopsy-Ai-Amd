
🚀 Autopsy AI

Enterprise Repository Intelligence Platform Powered by AMD Instinct™ MI300X

«AI-powered repository analysis, architecture discovery, security intelligence, and developer onboarding accelerated by locally hosted Large Language Models.»

---

🏆 AMD + TCS AI Hackathon 2026 Submission

Autopsy AI is an enterprise-grade Repository Intelligence Platform that enables engineering teams to understand, audit, secure, and document large codebases in minutes.

The platform automatically analyzes repositories, discovers architecture patterns, identifies dependencies, generates onboarding documentation, detects security risks, and provides AI-powered insights through a unified dashboard.

Unlike traditional AI-powered developer tools that rely on external API providers, Autopsy AI performs inference locally using Qwen3-Coder-30B-A3B-Instruct running directly on AMD Instinct™ MI300X GPUs.

---

 🎯 Problem Statement

Modern software repositories are:

- Large and complex
- Poorly documented
- Distributed across multiple services
- Difficult for new developers to understand
- Time-consuming to audit and secure

Organizations spend significant engineering effort on:

- Developer onboarding
- Architecture understanding
- Security reviews
- Documentation generation
- Repository audits

Autopsy AI reduces repository understanding from days to minutes using AI-powered repository intelligence.

---

 Core Features

 Repository Intelligence

- GitHub repository analysis
- Technology stack detection
- Architecture discovery
- Framework identification
- Dependency mapping
- Service relationship analysis

---

 AI-Powered Code Understanding

- Repository summarization
- Architecture explanation
- Developer onboarding guides
- Technical documentation generation
- Codebase Q&A

---

 Security Intelligence

- OWASP-based security analysis
- Secret detection
- Configuration review
- Dependency vulnerability assessment
- Risk scoring

---

 AI Model Discovery

- Detect AI models within repositories
- Identify inference entry points
- Analyze LLM integrations
- Map AI architecture patterns

---

Engineering Intelligence Dashboard

- Repository health insights
- Architecture summaries
- Security reports
- AI-generated recommendations
- Downloadable reports

---

 AMD Accelerated AI Architecture

Infrastructure

- AMD Developer Cloud
- AMD Instinct™ MI300X
- ROCm™ Software Stack

---

Local LLM Inference

Model:

Qwen/Qwen3-Coder-30B-A3B-Instruct

Loaded using:

AutoTokenizer
AutoModelForCausalLM

Accelerated with:

device_map="auto"
dtype=torch.bfloat16

---

 Innovation

Traditional AI Developer Tools

Frontend
   ↓
Backend
   ↓
OpenAI / Gemini / Claude API
   ↓
Response

Limitations

- API costs
- Vendor lock-in
- Internet dependency
- Privacy concerns
- Higher latency

---

Autopsy AI Approach

Frontend
   ↓
FastAPI Backend
   ↓
Qwen3-Coder-30B
   ↓
AMD Instinct MI300X
   ↓
Response

Benefits

✅ No API costs

✅ Enterprise privacy

✅ Lower latency

✅ Local inference

✅ GPU accelerated execution

✅ Production-ready deployment

---

 System Architecture

                ┌─────────────────────┐
                │     React Frontend  │
                └──────────┬──────────┘
                           │
                           ▼

                ┌─────────────────────┐
                │     FastAPI API     │
                └──────────┬──────────┘
                           │

       ┌───────────────────┼───────────────────┐
       ▼                   ▼                   ▼

┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Repo Scanner │   │ Security AI  │   │ AI Inspector │
└──────────────┘   └──────────────┘   └──────────────┘

                           │
                           ▼

             ┌─────────────────────────┐
             │  Qwen3-Coder-30B-A3B    │
             └───────────┬─────────────┘
                         │
                         ▼

             ┌─────────────────────────┐
             │ AMD Instinct MI300X GPU │
             └─────────────────────────┘

---

 AMD Hackathon Contributions

The original platform supported:

- Google Gemini
- OpenAI GPT
- Anthropic Claude
- OpenRouter

via external API calls.

For this hackathon we redesigned the AI layer.

Local Model Integration

Added:

backend/qwen_local.py

Responsibilities:

- Model loading
- Prompt formatting
- Tokenization
- Local inference
- GPU execution

---

AI Routing Layer

Modified:

backend/ai_helper.py

to route analysis requests directly to local inference rather than cloud APIs.

---

Performance Monitoring

Implemented runtime metrics including:

- Input Tokens
- Output Tokens
- Total Tokens
- Generation Time
- Throughput
- GPU Memory Usage

---

 Technology Stack

Frontend

- React
- Vite
- Tailwind CSS

Backend

- FastAPI
- Python

AI & ML

- Hugging Face Transformers
- PyTorch
- Qwen3-Coder-30B-A3B-Instruct
- Sentence Transformers

Vector & Knowledge Layer

- ChromaDB
- pgvector
- SQLAlchemy

Infrastructure

- AMD Instinct™ MI300X
- ROCm™

---

📁 Project Structure

Autopsy-AI/
├── frontend/
├── backend/
│   ├── services/
│   ├── main.py
│   ├── ai_helper.py
│   ├── qwen_local.py
│   ├── test_qwen.py
│   └── test_inference.py
├── README.md
└── requirements.txt

---

 Running the Project

Backend

cd backend

pip install -r requirements.txt

uvicorn main:app --host 0.0.0.0 --port 8000

Frontend

cd frontend

npm install

npm run dev

---

 Business Impact

Autopsy AI enables organizations to:

- Reduce onboarding time
- Improve developer productivity
- Accelerate architecture reviews
- Enhance repository visibility
- Improve security posture
- Enable AI-assisted engineering workflows

---

 Future Roadmap

- Multi-repository intelligence
- Agentic repository exploration
- Pull request review agents
- CI/CD integration
- Automated architecture diagrams
- Knowledge graph generation
- Enterprise governance workflows

---

Team

AMD + TCS AI Hackathon 2026

Repository:

https://github.com/ommsawant/Autopsy-Ai-Amd

---

 Acknowledgements

- AMD Developer Cloud
- AMD Instinct™ MI300X
- ROCm™ Platform
- Hugging Face
- Qwen Team
- FastAPI
- React

---

 Repository Intelligence Powered by AMD Accelerated AI
 
