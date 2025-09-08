# PaperRAG: Research Paper Querying with Retrieval-Augmented Generation

![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**PaperRAG** is an intelligent document retrieval system that uses Retrieval-Augmented Generation (RAG) to enable natural language querying of research papers and technical documents. Built with ChromaDB vector storage and SentenceTransformers embeddings, it provides semantic search capabilities for finding relevant content within your document collections.

## 🚀 Features

- **Multi-format Support**: Load and process PDF documents, text files, and more
- **Intelligent Chunking**: Automatically splits documents into optimal chunks for better retrieval
- **Semantic Search**: Uses sentence transformers for meaningful similarity-based retrieval
- **Persistent Storage**: ChromaDB vector database with persistent storage
- **Configurable Retrieval**: Adjustable similarity thresholds and result counts
- **Jupyter Integration**: Complete notebook-based workflow for experimentation

## 🏗️ Architecture

```mermaid
graph LR
    A[Documents] --> B[Document Loader]
    B --> C[Text Splitter]
    C --> D[Embedding Manager]
    D --> E[Vector Store]
    F[Query] --> G[RAG Retriever]
    G --> D
    G --> E
    G --> H[Retrieved Results]
```

### Core Components

1. **EmbeddingManager**: Handles text embedding generation using SentenceTransformers
2. **VectorStore**: Manages document embeddings in ChromaDB with persistent storage
3. **RAGRetriever**: Performs semantic search and retrieves relevant document chunks

## 📋 Prerequisites

- Python 3.8 or higher
- UV package manager (recommended) or pip

## 🛠️ Installation

### Using UV (Recommended)

```bash
# Clone the repository
git clone <repository-url>
cd RAG

# Create virtual environment
uv venv

# Activate virtual environment (Windows)
.venv\Scripts\activate

# Install dependencies
uv add langchain langchain-community langchain-core
uv add sentence-transformers chromadb scikit-learn
uv add pypdf pymupdf numpy
uv add jupyter ipykernel
```

### Using Pip

```bash
# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install langchain langchain-community langchain-core
pip install sentence-transformers chromadb scikit-learn
pip install pypdf pymupdf numpy jupyter ipykernel
```

## 📁 Project Structure

```
PaperRAG/
├── notebook/
│   └── document.ipynb          # Main RAG implementation notebook
├── data/
│   ├── pdf/                    # Place your PDF documents here
│   ├── text_files/             # Sample text files
│   └── vector_store/           # ChromaDB persistent storage
├── requirements.txt            # Python dependencies
├── pyproject.toml             # Project configuration
└── README.md                  # This file
```

## 🚀 Quick Start

### 1. Prepare Your Documents

Place your PDF research papers in the `data/pdf/` directory:

```bash
mkdir -p data/pdf
# Copy your PDF files to data/pdf/
```

### 2. Run the Jupyter Notebook

```bash
jupyter notebook notebook/document.ipynb
```

### 3. Execute the Cells

Run the notebook cells in order:

1. **Data Ingestion**: Load and process documents
2. **Embedding Generation**: Create vector embeddings
3. **Vector Storage**: Store embeddings in ChromaDB
4. **Document Chunking**: Split documents into retrievable chunks
5. **RAG Retrieval**: Query your documents

### 4. Query Your Documents

```python
# Example queries
results = RAG_Retriever.retrieve("What is machine learning?", top_k=3)
results = RAG_Retriever.retrieve("ReLU activation function", top_k=5, score_threshold=0.3)
```

## 🔧 Configuration

### Embedding Model

Change the embedding model in the `EmbeddingManager`:

```python
# Default: all-MiniLM-L6-v2 (384 dimensions, fast)
embedding_manager = EmbeddingManager("all-MiniLM-L6-v2")

# Alternative models:
# embedding_manager = EmbeddingManager("all-mpnet-base-v2")  # Higher quality
# embedding_manager = EmbeddingManager("paraphrase-multilingual-MiniLM-L12-v2")  # Multilingual
```

### Chunking Parameters

Adjust document chunking in the `split_documents` function:

```python
chunks = split_documents(
    documents, 
    chunk_size=800,     # Characters per chunk
    chunk_overlap=200   # Overlap between chunks
)
```

### Retrieval Settings

Customize retrieval behavior:

```python
results = RAG_Retriever.retrieve(
    query="your query",
    top_k=5,                    # Number of results
    score_threshold=0.2         # Minimum similarity score (0-1)
)
```

## 📊 Usage Examples

### Basic Document Retrieval

```python
# Initialize the retriever
RAG_Retriever = RAGRetriever(vectorstore, embedding_manager)

# Query for specific topics
ml_results = RAG_Retriever.retrieve("machine learning algorithms")
dl_results = RAG_Retriever.retrieve("deep learning neural networks")

# Print results
for result in ml_results:
    print(f"Score: {result['similarity_score']:.3f}")
    print(f"Content: {result['content'][:200]}...")
    print(f"Source: {result['metadata'].get('source', 'Unknown')}")
    print("-" * 50)
```

### Advanced Filtering

```python
# High-precision search
precise_results = RAG_Retriever.retrieve(
    "convolutional neural networks", 
    top_k=3, 
    score_threshold=0.7
)

# Broad exploration
broad_results = RAG_Retriever.retrieve(
    "artificial intelligence", 
    top_k=10, 
    score_threshold=0.1
)
```

## 🎯 Key Features Explained

### Semantic Search
- Uses SentenceTransformers for contextual understanding
- Finds conceptually similar content, not just keyword matches
- Supports technical terminology and research concepts

### Persistent Storage
- ChromaDB maintains your embeddings between sessions
- No need to re-process documents on restart
- Incremental document addition supported

### Configurable Chunking
- Recursive character text splitting for optimal chunk sizes
- Preserves document structure and context
- Overlapping chunks ensure continuity

## 🔍 Supported File Formats

- **PDF**: Research papers, technical documents (via PyMuPDF)
- **Text**: Plain text files, markdown documents
- **Extensible**: Easy to add support for DOCX, HTML, etc.

## 🧪 Development and Experimentation

The Jupyter notebook environment provides:

- **Interactive Development**: Test queries and see results immediately
- **Parameter Tuning**: Experiment with different embedding models and chunk sizes
- **Result Analysis**: Examine similarity scores and retrieved content
- **Visualization**: Add plots for embedding distributions and retrieval metrics

## 📈 Performance Tips

1. **Embedding Model Selection**:
   - `all-MiniLM-L6-v2`: Fast, good for most use cases
   - `all-mpnet-base-v2`: Better quality, slower processing

2. **Chunk Size Optimization**:
   - Smaller chunks (400-600): Better for specific facts
   - Larger chunks (800-1200): Better for contextual understanding

3. **Collection Management**:
   - Monitor collection size: `vectorstore.collection.count()`
   - Clear collection if needed: `vectorstore.collection.delete()`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [LangChain](https://github.com/langchain-ai/langchain) for document processing utilities
- [SentenceTransformers](https://github.com/UKPLab/sentence-transformers) for embedding generation
- [ChromaDB](https://github.com/chroma-core/chroma) for vector storage
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) for PDF processing

## 📚 Citation

If you use PaperRAG in your research, please cite:

```bibtex
@software{paperrag2024,
  title={PaperRAG: Research Paper Querying with Retrieval-Augmented Generation},
  author={Your Name},
  year={2024},
  url={https://github.com/yourusername/paperrag}
}
```

## 🐛 Troubleshooting

### Common Issues

1. **"No module named 'sentence_transformers'"**
   ```bash
   uv add sentence-transformers
   ```

2. **ChromaDB permission errors**
   - Ensure write permissions to `data/vector_store/`
   - Try deleting the vector store directory and recreating

3. **Out of memory errors**
   - Reduce batch size in embedding generation
   - Use smaller embedding models
   - Process documents in smaller batches

4. **Poor retrieval results**
   - Check document content quality
   - Adjust chunk sizes
   - Lower similarity threshold
   - Try different embedding models

For more issues, please check the [Issues](https://github.com/yourusername/paperrag/issues) section.

---

**Happy Querying! 🔍📚**
