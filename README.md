# 🚀 Intelligent Phi-Powered RAG Agent

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-green.svg)](https://openai.com/)
[![AWS](https://img.shields.io/badge/AWS-S3-orange.svg)](https://aws.amazon.com/s3/)
[![LanceDB](https://img.shields.io/badge/LanceDB-Vector%20Store-purple.svg)](https://lancedb.com/)
[![Phi Framework](https://img.shields.io/badge/Phi-Framework-red.svg)](https://www.phidata.com/)

An advanced AI-powered document intelligence system that transforms PDF documentation into an intelligent, queryable knowledge base using Retrieval-Augmented Generation (RAG) technology with AWS S3 integration and intelligent caching.

## 📖 Full Documentation

For comprehensive documentation, implementation details, live demonstrations, and visual walkthroughs, please visit:

### 🌐 **[https://damilareadekeye.com/works/software/intelligent-phi-powered-rag-agent/](https://damilareadekeye.com/works/software/intelligent-phi-powered-rag-agent/)**

## 🎯 Overview

The Intelligent Phi-Powered RAG Agent is a sophisticated implementation of Retrieval-Augmented Generation technology designed to:

- 📚 Process and index PDF documents from AWS S3
- 🧠 Create semantic vector embeddings using OpenAI's text-embedding-3-small
- 💾 Implement intelligent caching with Google Drive persistence
- ⚡ Deliver sub-4-second query responses
- 🔍 Provide context-aware answers from multiple technical documents

## ✨ Key Features

- **Cloud-Native Architecture**: Seamless AWS S3 integration for document storage
- **Intelligent Caching**: 95% performance improvement with Google Drive persistence
- **Vector Search**: LanceDB-powered semantic search capabilities
- **Real-Time Processing**: Sub-4-second response times for complex queries
- **Phi Framework**: Advanced agent orchestration with tool call visualization
- **Auto-Cache Management**: Smart metadata tracking for cache validation

## 🛠️ Technology Stack

```python
# Core Technologies
- Python 3.9+
- OpenAI GPT-4o-mini
- Phi Agent Framework
- LanceDB Vector Database
- AWS S3 + Boto3
- Google Colab Integration
```

## 📋 Prerequisites

- Python 3.9 or higher
- AWS Account with S3 access
- OpenAI API key
- Google Colab (optional, for cloud execution)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/damilareadekeye/intelligent-phi-powered-rag-agent.git
cd intelligent-phi-powered-rag-agent
```

### 2. Install Dependencies

```bash
pip install agno lancedb openai pypdf boto3 phidata
pip install "fastapi[standard]" sqlalchemy
```

### 3. Configure Environment

```python
# Set your credentials
export OPENAI_API_KEY="your-api-key"
export AWS_ACCESS_KEY_ID="your-aws-key"
export AWS_SECRET_ACCESS_KEY="your-aws-secret"
export AWS_DEFAULT_REGION="eu-north-1"
```

### 4. Run the Agent

```python
python main.py
```

## 💻 Usage Example

```python
# Initialize the agent
from intelligent_rag_agent import create_knowledge_base, create_ai_agent

# Load PDFs from S3
pdf_urls = list_public_pdf_urls(AWS_S3_BUCKET, PDF_FOLDER)

# Create knowledge base with caching
knowledge_base = create_knowledge_base(pdf_urls)

# Initialize AI Agent
agent = create_ai_agent(knowledge_base)

# Query the agent
user_query = "What metrics return word count in DataForSEO?"
agent.print_response(user_query, stream=True)
```

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Cache Load Time | 1.23s |
| Query Response Time | 3.9s |
| Cache Performance Gain | 95% |
| Documents Processed | 12 PDFs |

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│   AWS S3        │────▶│ PDF Processor │────▶│  Google Drive   │
│  (PDF Storage)  │     │              │     │   (Cache)       │
└─────────────────┘     └──────────────┘     └─────────────────┘
         │                      │                      │
         ▼                      ▼                      ▼
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  OpenAI         │────▶│   LanceDB    │────▶│   Phi Agent     │
│  Embeddings     │     │ Vector Store │     │   Framework     │
└─────────────────┘     └──────────────┘     └─────────────────┘
                                │
                                ▼
                        ┌──────────────┐
                        │   GPT-4o     │
                        │   Response   │
                        └──────────────┘
```

## 🔍 Features in Detail

### Intelligent Caching System
- Automatic Google Drive integration for persistent storage
- Metadata tracking for cache validation
- 95% reduction in processing time on subsequent runs

### Vector Search Capabilities
- LanceDB for high-performance vector storage
- Semantic similarity matching
- Sub-second retrieval for large document collections

### Cloud Integration
- AWS S3 for scalable PDF storage
- Boto3 SDK for efficient S3 operations
- Automatic URL generation for public access

## 📸 Screenshots & Demo

For live demonstrations, execution screenshots, and detailed walkthroughs, visit the [full documentation](https://damilareadekeye.com/works/software/intelligent-phi-powered-rag-agent/).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📬 Contact

**Damilare Lekan Adekeye**

- Portfolio: [damilareadekeye.com](https://damilareadekeye.com)
- Project Details: [View Full Documentation](https://damilareadekeye.com/works/software/intelligent-phi-powered-rag-agent/)
- Contact: [damilareadekeye.com/contact](https://damilareadekeye.com/contact)
- GitHub: [@damilareadekeye](https://github.com/damilareadekeye)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenAI for GPT-4 and embedding models
- Phi Framework team for the agent orchestration framework
- LanceDB for vector database capabilities
- AWS for cloud infrastructure

## ⭐ Star History

If you find this project useful, please consider giving it a star ⭐ on GitHub!

---

<p align="center">
  Built with ❤️ by <a href="https://damilareadekeye.com">Damilare Lekan Adekeye</a>
</p>

