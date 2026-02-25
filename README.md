# CORAMA Showcase 🏢🤖

> **Note:** This is a showcase repository demonstrating my architectural contributions and technical capabilities as a Software Engineer at the **Illinois Hispanic Chamber of Commerce (IHCC)**. The full source code is proprietary and private.

## Overview
CORAMA is a production SaaS platform designed to streamline operations and provide AI-assisted insights for businesses. Built with a monolithic **Flask** backend and a **React** frontend, it heavily relies on vector databases and language models to serve intelligent queries.

My primary role involved modernizing the architecture, tackling technical debt in an 18,000+ line Python codebase, and transitioning the infrastructure to more resilient cloud components.

## Technical Stack
- **Backend**: Python, Flask, Gunicorn
- **Vector Database**: Qdrant Cloud (Migrated from local FAISS)
- **AI/ML**: OpenAI GPT-4 API, Sentence Transformers
- **Frontend**: React (TypeScript)
- **Deployment**: Render (PaaS)

## Key Contributions & Architectural Upgrades

### 1. Vector Database Migration (FAISS -> Qdrant Cloud)
**Problem:** The legacy system used FAISS for local vector search, which coupled the application state to the server's disk, preventing cloud-native horizontal scaling.
**Solution:**
- Integrated the official **Qdrant SDK**, decoupling the dense vector indices from the application layer.
- Refactored `app.py` to communicate with the Qdrant Cloud cluster, ensuring persistent, fast, and scalable similarity searches.
- Cleaned up obsolete modules (`vector_store.py`, `vector_analysis.py`).

### 2. Monolith Refactoring & Code Cleanup
- Standardized API key naming and dependency management across the entirely of the massive `app.py` script.
- Eliminated redundant code paths and modernized the authentication flow.

### 3. Feature Release: The CORAMA Directory (PR #10)
- Designed and merged a major release containing **+3,738 lines of code** across 18 files.
- **Backend:** Redesigned the PDF generation service to create highly formatted, downloadable business reports dynamically.
- **AI Assistant:** Improved prompt engineering and context injection for the conversational AI module.
- **Frontend:** Adjusted the React App router and updated the global typography system to 'Poppins'.

### 4. Zero-Downtime Deployment Prep
- Implemented `/health` endpoints in Flask to allow **Render**'s automated orchestrator to verify container readiness before directing production traffic, achieving seamless deployments.

## Code Sample: Qdrant Integration Pattern
*The following is an architectural representation of how the vector embedding retrieval was structured.*

```python
from qdrant_client import QdrantClient
from qdrant_client.http.models import Filter, FieldCondition, MatchValue

class VectorDBService:
    def __init__(self, cluster_url: str, api_key: str):
        self.client = QdrantClient(url=cluster_url, api_key=api_key)
        self.collection_name = "business_knowledge_base"

    def search_similar_documents(self, query_vector: list, limit: int = 5):
        """
        Retrieves context items based on vector similarity 
        for injection into the GPT-4 prompt context.
        """
        search_result = self.client.search(
            collection_name=self.collection_name,
            query_vector=query_vector,
            limit=limit,
            query_filter=Filter(
                must=[
                    FieldCondition(
                        key="status",
                        match=MatchValue(value="active")
                    )
                ]
            )
        )
        return [hit.payload for hit in search_result]
```

---
*Developed by Mario Adrian Ornelas Cortes during tenure at IHCC.*
