# ✈️ Air India RAG Bot

A Retrieval-Augmented Generation (RAG) chatbot powered by AWS Bedrock and LangChain that answers questions about Air India using document-based knowledge retrieval.

## 📋 Overview

This application implements a sophisticated question-answering system that uses:
- **RAG Architecture**: Combines document retrieval with generative AI for accurate, context-aware responses
- **AWS Bedrock**: Leverages Amazon's Nova Pro and Titan embedding models for state-of-the-art AI capabilities
- **Vector Search**: Uses ChromaDB for efficient semantic search across Air India documents
- **Streamlit UI**: Provides an intuitive web interface for user interactions

## 🏗️ Architecture

The application follows a modular RAG architecture:

1. **Document Processing**: PDF documents are loaded from the `AirIndia/` directory
2. **Text Splitting**: Documents are chunked into manageable pieces (1000 chars with 200 char overlap)
3. **Embedding Generation**: Amazon Titan Embed Text v2 creates vector embeddings
4. **Vector Storage**: ChromaDB stores embeddings for fast similarity search
5. **Query Processing**: User questions are embedded and matched against the vector store
6. **Response Generation**: Amazon Nova Pro generates contextual answers using retrieved documents

```
User Query → Vector Search → Context Retrieval → LLM Generation → Response
```

## 📁 Project Structure

```
Air_india_RAG_bot/
├── AirIndia/                          # PDF documents directory
│   ├── Aiesl Employees service regulation.pdf
│   ├── Air India Fact Sheet.pdf
│   ├── Domestic Routes Feb 2025.pdf
│   ├── International Routes Feb 2025.pdf
│   └── List of Major Air India Disasters.pdf
├── chroma_vectorestore/               # Vector database (auto-generated)
├── app.py                             # Streamlit web interface
├── main.py                            # Core RAG implementation
├── chat_bot.py                        # Command-line chatbot interface
├── test.py                            # AWS Bedrock connectivity test
├── pyproject.toml                     # Project metadata
└── README.md                          # This file
```

## 🔧 Core Components

### 1. **main.py** / **chat_bot.py**
Main RAG implementation containing:
- `AmazonTitanEmbedding`: Custom LangChain embeddings class with token truncation
- Document loading and chunking logic
- Vector store initialization
- `get_response()`: Query processing and response generation

### 2. **app.py**
Streamlit web application providing:
- Clean, user-friendly interface
- Real-time question answering
- Error handling and user feedback

### 3. **AmazonTitanEmbedding Class**
Custom embedding implementation with:
- AWS Bedrock integration
- Token-aware text truncation (8000 token limit)
- Batch document embedding with error handling

## 🚀 Getting Started

### Prerequisites

1. **Python 3.10+**
2. **AWS Account** with Bedrock access
3. **AWS Credentials** configured with appropriate permissions

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd Air_india_RAG_bot
```

2. **Create a virtual environment**:
```bash
python -m venv myenv
```

3. **Activate the virtual environment**:
   - Windows:
     ```bash
     myenv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```

4. **Install dependencies**:
```bash
pip install langchain langchain-community langchain-chroma streamlit boto3 pypdf tiktoken
```

### AWS Configuration

Ensure your AWS credentials are configured with access to:
- **Amazon Bedrock Runtime**
- **Models**:
  - `amazon.titan-embed-text-v2:0` (Embeddings)
  - `us.amazon.nova-pro-v1:0` (Text Generation)

Configure credentials via:
```bash
aws configure
```
Or set environment variables:
```bash
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

### First-Time Setup

**Important**: Before running the application for the first time, you need to create the vector store:

1. Ensure PDF documents are in the `AirIndia/` directory
2. The vector store creation code is already enabled in `main.py` and `chat_bot.py` (lines 11-17 and 61-62)
3. Run either script once to generate embeddings:
```bash
python main.py
```
This will:
- Load all PDFs from `AirIndia/` directory
- Split documents into chunks
- Generate embeddings using Amazon Titan
- Store vectors in `chroma_vectorestore/` directory

**Note**: After initial setup, you may want to comment out lines 11-17 and 61-62 to avoid re-processing documents on every run.

## 💻 Usage

### Option 1: Streamlit Web Interface (Recommended)

```bash
streamlit run app.py
```

Then open your browser to `http://localhost:8501`

Features:
- Clean, intuitive interface
- Real-time responses
- Error handling with user-friendly messages

### Option 2: Command-Line Chatbot

```bash
python chat_bot.py
```

Interactive terminal session:
```
--- Air India RAG Chatbot (Type 'exit' to stop) ---

You: What are Air India's domestic routes?
Thinking...
Assistant: [Response based on retrieved documents]

You: exit
Goodbye!
```

### Option 3: Programmatic Access

```python
from main import get_response

result = get_response("Tell me about Air India's fleet")
print(result['output']['message']['content'][0]['text'])
```

## 🔍 How It Works

### Query Flow

1. **User submits a question** via Streamlit UI or command line
2. **Question is embedded** using Amazon Titan embeddings
3. **Similarity search** retrieves top 3 relevant document chunks from ChromaDB
4. **Prompt construction** combines retrieved context with user question
5. **LLM generates answer** using Amazon Nova Pro with:
   - Max tokens: 300 (main.py) / 500 (chat_bot.py)
   - Temperature: 0 / 0.1 (deterministic responses)
   - Top-p: 0.1 (focused generation)
   - Top-k: 20

### Prompt Template

```python
You are a helpful assistant. Use the following context to answer the user's question.
The context is a collection of documents that may contain relevant information 
about Air India, its operations, policies, and other related topics.

Context:
{retrieved_documents}

User's Question:
{user_question}
```

## 📊 Knowledge Base

The system is pre-loaded with Air India documents covering:
- ✅ Employee service regulations (AIESL)
- ✅ Air India fact sheet
- ✅ Domestic flight routes (Feb 2025)
- ✅ International flight routes (Feb 2025)
- ✅ Historical incidents and safety information

To add new documents: Simply place PDF files in the `AirIndia/` directory and re-run the document processing steps.

## ⚙️ Configuration

### Embedding Parameters
- **Model**: `amazon.titan-embed-text-v2:0`
- **Max Tokens**: 8000
- **Region**: us-east-1

### Text Splitting
- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 200 characters

### LLM Parameters
- **Model**: `us.amazon.nova-pro-v1:0`
- **Max Tokens**: 300-500
- **Temperature**: 0-0.1 (deterministic)
- **Top-P**: 0.1
- **Top-K**: 20

### Vector Store
- **Database**: ChromaDB
- **Collection**: example_collection
- **Similarity Search**: Top 3 documents

## 🛠️ Customization

### Adding New Documents

1. Place PDF files in `AirIndia/` directory
2. Uncomment document processing code in `main.py`:
   ```python
   loader = PyPDFDirectoryLoader("AirIndia", glob="**/*.pdf")
   documents = loader.load()
   # ... rest of processing code
   ```
3. Run the script to update vector store

### Adjusting Response Quality

**For more detailed answers**:
```python
ige_inf_params = {"maxTokens": 1000, "temperature": 0.2}
```

**For more focused answers**:
```python
ige_inf_params = {"maxTokens": 200, "temperature": 0}
```

**Retrieve more context**:
```python
docs_from_vector_store = vector_store.similarity_search(question, k=5)
```

## 🔒 Security Notes

- AWS credentials should never be committed to version control
- Use IAM roles with least-privilege access
- Consider using AWS Secrets Manager for production deployments
- The `.gitignore` excludes sensitive files and the vector store

## 📝 Dependencies

Core libraries:
- `langchain` - LLM application framework
- `langchain-community` - Community integrations
- `langchain-chroma` - ChromaDB vector store
- `boto3` - AWS SDK for Python
- `streamlit` - Web UI framework
- `pypdf` - PDF processing
- `tiktoken` - Token counting and truncation

## 🐛 Troubleshooting

### "No module named 'langchain'"
```bash
pip install langchain langchain-community langchain-chroma
```

### "Unable to locate credentials"
Configure AWS credentials:
```bash
aws configure
```

### "Model not found" or Access Denied
Ensure you have:
1. Enabled Amazon Bedrock in your AWS account
2. Requested access to Nova Pro and Titan models
3. Proper IAM permissions for bedrock-runtime

### Empty or Poor Quality Answers
- Check if vector store is properly initialized
- Verify documents are in `AirIndia/` directory
- Increase `k` value in similarity search
- Adjust LLM temperature and max tokens

## 🚦 Testing

Test AWS Bedrock connectivity:
```bash
python test.py
```

This will list available foundation models in your region.

## 📈 Future Enhancements

Potential improvements:
- [ ] Add conversation history management
- [ ] Implement document caching
- [ ] Add multi-language support
- [ ] Create REST API with FastAPI
- [ ] Add user authentication
- [ ] Implement feedback mechanism
- [ ] Add source citation in responses
- [ ] Deploy to AWS Lambda/EC2

## 📄 License

This project is for educational and demonstration purposes.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For issues or questions:
- Check the troubleshooting section
- Review AWS Bedrock documentation
- Open an issue in the repository

---

**Built with** ❤️ **using AWS Bedrock, LangChain, and Streamlit**
