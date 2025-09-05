# Document Processing System

A sophisticated document processing system with FastAPI backend and Streamlit UI, featuring multi-format document parsing, AI-powered entity extraction, summarization, and human-in-the-loop feedback capabilities.

## Features

- **Document Upload**: Upload PDF, TXT, MD, and DOCX files for processing
- **Status Tracking**: Monitor the status of document processing
- **Summarization**: Generate summaries of processed documents
- **Q&A**: Ask questions about the uploaded documents (mock implementation)
- **Agent System**: Extensible agent-based architecture for document processing
- **LangSmith Integration**: Optional integration with LangSmith for logging and tracing

## Prerequisites

- Python 3.8+
- pip (Python package manager)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd parser
   ```

2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   - Copy `.env.example` to `.env`
   - Update the `.env` file with your configuration (if needed)

## Running the Application

### Backend (FastAPI)

Start the FastAPI backend server:
```bash
uvicorn doc_processor.app.main:app --reload
```

The API will be available at `http://localhost:8000`

### Frontend (Streamlit)

In a separate terminal, start the Streamlit UI:
```bash
streamlit run doc_processor/frontend/app.py
```

The UI will be available at `http://localhost:8501`

## API Endpoints

- `POST /api/v1/upload`: Upload a document for processing
- `GET /api/v1/status/{id}`: Get the status of a document
- `GET /api/v1/summaries/{id}`: Get the summary of a processed document
- `POST /api/v1/qa`: Ask a question about a document (mock implementation)

## Project Structure

```
doc_processor/
├── app/
│   ├── api/               # API endpoints
│   ├── core/              # Core application configuration
│   ├── models/            # Data models
│   ├── services/          # Business logic and services
│   ├── utils/             # Utility functions
│   └── main.py            # FastAPI application
├── frontend/              # Streamlit UI
├── tests/                 # Unit and integration tests
└── data/                  # Uploaded documents and metadata
```

## Testing

Run the test suite with pytest:
```bash
pytest
```

## Configuration

Edit the `.env` file to configure the application:

```env
# Application settings
DEBUG=True
LOG_LEVEL=INFO

# Server settings
HOST=0.0.0.0
PORT=8000

# File upload settings
UPLOAD_FOLDER=./data/uploads
MAX_CONTENT_LENGTH=16777216  # 16MB in bytes
ALLOWED_EXTENSIONS=pdf,txt,md,docx

# LangSmith settings (optional)
# LANGSMITH_API_KEY=your_api_key_here
# LANGSMITH_PROJECT=doc-processor
```

---

## Milestone 3: Agent Workflows - Deep Dive

This section provides a comprehensive overview of Milestone 3's implementation, detailing the complete agent workflow architecture including summarization, entity extraction, Q&A, cross-agent validation, and rollback mechanisms.

### 🎯 Overview

Milestone 3 implements sophisticated multi-agent workflows with the following core components:

1. **Summarization Agent Workflow** - Multi-level summarization (section, document, corpus)
2. **Entity Extraction Agent Workflow** - Intelligent entity extraction and tagging
3. **Q&A Agent Workflow** - Natural language question answering over document corpus
4. **Cross-Agent Validation & Rollback** - Quality assurance and error recovery
5. **Exception Handling** - Robust error management across all agent workflows

### 🏗️ Agent Architecture Overview

```
WorkflowOrchestrator
├── Core Processing Agents
│   ├── SummarizationAgent (section/document/corpus)
│   ├── EntityAgent (extraction & tagging)
│   └── QAAgent (semantic question answering)
├── Quality Assurance Agents
│   ├── ValidationAgent (cross-agent validation)
│   └── CriticAgent (disagreement tracking)
└── Support Agents
    ├── ContentReviewAgent (bias detection)
    ├── SecurityAgent (compliance checks)
    └── PerformanceAgent (metrics tracking)
```

---

## 🔄 1. Summarization Agent Workflow

### Multi-Level Summarization Architecture

The `SummarizationAgent` implements three distinct summarization levels:

#### Section-Level Summarization
```python
# services/agents/summarization_agent.py
def generate_summary_prompt(self, document_content: str, summary_type: str = "section"):
    return f"""Summarize this section. Return ONLY JSON:
    {
      "section_summary": "summary",
      "key_points": ["point1", "point2"],
      "entities": ["entity1", "entity2"]
    }"""
```

**Features:**
- **Granular Processing**: Individual section analysis with context preservation
- **Key Point Extraction**: Structured identification of important information
- **Entity Recognition**: Section-specific entity identification
- **Contextual Awareness**: Maintains section hierarchy and relationships

#### Document-Level Summarization
```python
# Document-level processing workflow
async def _execute_summarization_workflow(self, document: Document, workflow_id: str):
    document_content = self.summarization_agent.get_document_content(max_length=7000)
    prompt = self.summarization_agent.generate_summary_prompt(document_content, "document")
    
    response = await asyncio.to_thread(
        self.user_proxy.initiate_chat,
        self.summarization_agent,
        message=prompt
    )
```

**Output Structure:**
```json
{
  "summary": "Comprehensive document summary",
  "key_points": ["point1", "point2", "point3"],
  "entities_mentioned": ["entity1", "entity2"],
  "main_topics": ["topic1", "topic2"],
  "document_type": "report/contract/legal/technical"
}
```

#### Corpus-Level Summarization
```python
# Corpus-level analysis
async def execute_corpus_workflow(self, documents: List[Document], workflow_type: str):
    corpus_content = self._aggregate_corpus_content(documents)
    prompt = self.summarization_agent.generate_summary_prompt(corpus_content, "corpus")
```

**Features:**
- **Cross-Document Analysis**: Identifies patterns and themes across multiple documents
- **Relationship Mapping**: Documents connections and dependencies
- **Common Theme Extraction**: Discovers shared topics and concepts
- **Aggregate Insights**: Synthesizes insights from entire document collections

### Summarization Workflow Execution

#### Sequential Processing Pipeline
```python
# services/agents/workflow_orchestrator.py
async def _execute_full_workflow(self, document: Document, workflow_id: str):
    # 1. Summarization
    summarization_result = await self._execute_summarization_workflow(document, workflow_id, context)
    agent_results["summarization_agent"] = summarization_result.get("agent_results", {})
    
    # 2. Cross-validation with other agents
    if agent_results.get("entity_agent") or agent_results.get("summarization_agent"):
        validation_result = await self._validate_workflow_results({
            "agent_results": agent_results
        }, document, workflow_id)
```

---

## 🏷️ 2. Entity Extraction Agent Workflow

### Intelligent Entity Processing

The `EntityAgent` implements sophisticated entity extraction with confidence scoring and relationship mapping:

#### Core Entity Extraction
```python
# services/agents/entity_agent.py
class EntityAgent(BaseAutoGenAgent):
    system_message = """You are an expert entity extraction agent. Your role is to:
    1. Extract named entities from documents (people, organizations, locations, dates, etc.)
    2. Categorize and tag entities appropriately
    3. Validate entity quality and relevance
    4. Identify relationships between entities
    5. Provide confidence scores for extractions
    """
```

#### Entity Workflow Processing
```python
async def _execute_entity_workflow(self, document: Document, workflow_id: str):
    document_content = self.entity_agent.get_document_content(max_length=6000)
    entity_types = context.get("entity_types") if context else None
    prompt = self.entity_agent.generate_entity_prompt(document_content, entity_types)
    
    response = await asyncio.to_thread(
        self.user_proxy.initiate_chat,
        self.entity_agent,
        message=prompt
    )
```

### Entity Types & Classification

#### Supported Entity Categories
```python
# models/entity.py
class EntityType(str, Enum):
    PERSON = "PERSON"           # People and individuals
    ORG = "ORG"                # Organizations and companies
    GPE = "GPE"                # Geopolitical entities
    LOCATION = "LOCATION"       # Physical locations
    DATE = "DATE"              # Dates and temporal expressions
    MONEY = "MONEY"            # Monetary amounts and values
    PRODUCT = "PRODUCT"        # Products and services
    EVENT = "EVENT"            # Events and occurrences
    LAW = "LAW"                # Legal references and regulations
    MISC = "MISC"              # Miscellaneous entities
```

#### Advanced Entity Features
```json
{
  "entities": [
    {
      "text": "Microsoft Corporation",
      "type": "ORG",
      "confidence": 0.95,
      "start_pos": 125,
      "end_pos": 145,
      "context": "surrounding text context",
      "metadata": {
        "section": "Company Overview",
        "page": 2,
        "aliases": ["Microsoft", "MSFT"],
        "industry": "Technology"
      }
    }
  ],
  "entity_relationships": [
    {
      "entity1": "Satya Nadella",
      "entity2": "Microsoft Corporation",
      "relationship": "CEO_OF",
      "confidence": 0.92,
      "evidence": "supporting text"
    }
  ],
  "entity_categories": {
    "organizations": 5,
    "people": 8,
    "locations": 3,
    "dates": 12
  }
}
```

---

## ❓ 3. Q&A Agent Workflow

### Natural Language Question Answering

The `QAAgent` implements sophisticated question answering using semantic search and context analysis:

#### Semantic Question Processing
```python
# services/agents/qa_agent.py
async def generate_qa_prompt(self, document_content: str, question: str, context: Optional[Dict[str, Any]]):
    # Use semantic search to find most relevant content
    relevant_content = await self._find_relevant_content_semantic(question, document_content)
    
    return f"""Answer question. Return ONLY JSON:
    Question: {question}
    Document: {document_content}
    Most relevant content: {relevant_content}
    """
```

#### Semantic Content Discovery
```python
async def _find_relevant_content_semantic(self, question: str, document_content: str):
    # Split document into chunks for semantic search
    chunks = self.embedding_service.chunk_text(document_content)
    
    # Get embeddings for question and chunks
    question_embedding = await self.embedding_service.embed_text(question)
    
    # Find most similar chunks using cosine similarity
    similarities = []
    for chunk in chunks:
        chunk_embedding = await self.embedding_service.embed_text(chunk['text'])
        similarity = self.embedding_service.cosine_similarity(question_embedding, chunk_embedding)
        similarities.append((chunk['text'], similarity))
    
    # Return top 3 most relevant chunks
    similarities.sort(key=lambda x: x[1], reverse=True)
    return "\n\n".join([chunk_text for chunk_text, _ in similarities[:3]])
```

### Q&A Workflow Types

#### Single Document Q&A
```python
# API endpoint: POST /documents/{document_id}/qa
async def ask_document_question(document_id: str, question_request: QuestionRequest):
    workflow_result = await autogen_orchestrator.execute_document_workflow(
        document=document,
        workflow_type="qa",
        context={"question": question_request.question}
    )
```

#### Corpus-Wide Q&A
```python
# API endpoint: POST /corpus/qa
async def ask_corpus_question(corpus_request: CorpusWorkflowRequest):
    qa_result = await qa_service.answer_corpus_question(
        question=question_request.question,
        documents=documents,
        top_k=10,
        min_similarity=0.3
    )
```

### Q&A Response Structure
```json
{
  "answer": "Direct answer to the question",
  "evidence": "Supporting evidence from document",
  "confidence": 0.87,
  "reasoning": "Step-by-step reasoning process",
  "sources": "Specific document sections used",
  "related_information": "Additional relevant context",
  "limitations": "Known limitations of the answer",
  "semantic_relevance": "Relevance assessment"
}
```

---

## ✅ 4. Cross-Agent Validation & Rollback

### Validation Agent Architecture

The `ValidationAgent` implements comprehensive quality assurance across all agent outputs:

#### Quality Threshold Management
```python
# services/agents/validation_agent.py
class ValidationAgent(BaseAutoGenAgent):
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.quality_thresholds = {
            "summary_accuracy": 0.8,
            "entity_confidence": 0.7,
            "qa_confidence": 0.75,
            "consistency": 0.85
        }
```

#### Cross-Agent Validation Process
```python
async def _validate_workflow_results(self, workflow_result: Dict[str, Any], document: Document):
    agent_results = workflow_result.get("agent_results", {})
    document_content = self.validation_agent.get_document_content()
    validation_prompt = self.validation_agent.generate_validation_prompt(agent_results, document_content)
    
    response = await asyncio.to_thread(
        self.user_proxy.initiate_chat,
        self.validation_agent,
        message=validation_prompt
    )
```

### Validation Criteria & Metrics

#### Quality Assessment Framework
```json
{
  "validation_results": {
    "summarization_agent": {
      "accuracy_score": 0.92,
      "completeness_score": 0.88,
      "relevance_score": 0.90,
      "issues": ["minor_detail_omission"],
      "strengths": ["comprehensive_coverage", "clear_structure"]
    },
    "entity_agent": {
      "precision_score": 0.85,
      "recall_score": 0.80,
      "confidence_distribution": {
        "high": 0.7,
        "medium": 0.2,
        "low": 0.1
      }
    }
  },
  "cross_validation": {
    "consistency_score": 0.87,
    "conflicting_information": [],
    "supporting_evidence": ["entity_summary_alignment", "qa_evidence_consistency"]
  },
  "rollback_decision": false,
  "rollback_reason": null
}
```

### Automatic Rollback System

#### Rollback Trigger Conditions
```python
# services/agents/workflow_orchestrator.py
if validation_result.get("rollback_decision", False):
    logger.warning(f"Validation failed for workflow {workflow_id}, triggering rollback")
    rollback_result = await self._execute_rollback(workflow_id, workflow_type, "Validation failed")
    result["rollback_executed"] = True
    result["rollback_result"] = rollback_result
```

#### Rollback Execution Strategy
```python
async def _execute_rollback(self, workflow_id: str, workflow_type: str, error_reason: str):
    self.active_workflows[workflow_id]["rollback_attempts"] += 1
    
    return {
        "rollback_status": "completed",
        "rollback_method": "autogen_retry_required",
        "original_error": error_reason,
        "requires_manual_intervention": True,
        "attempts": self.active_workflows[workflow_id]["rollback_attempts"]
    }
```

---

## 🛡️ 5. Exception Handling in Generated Content

### Comprehensive Error Management

#### Multi-Level Exception Handling
```python
# Global exception handling in main.py
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error(f"Unhandled exception: {str(exc)}", exc_info=True)
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={
            "detail": "Internal server error",
            "status_code": status.HTTP_500_INTERNAL_SERVER_ERROR,
            "error": "InternalServerError"
        }
    )
```

#### Agent-Level Error Recovery
```python
# services/agents/workflow_orchestrator.py
async def execute_document_workflow(self, document: Document, workflow_type: str):
    try:
        # Execute workflow logic
        result = await self._execute_workflow_logic(document, workflow_type)
        return result
    except Exception as e:
        self.logger.error(f"AutoGen workflow {workflow_id} failed: {str(e)}", exc_info=True)
        
        # Attempt rollback if configured
        rollback_result = None
        if self.active_workflows[workflow_id]["rollback_attempts"] < 3:
            try:
                rollback_result = await self._execute_rollback(workflow_id, workflow_type, str(e))
            except Exception as rollback_error:
                self.logger.error(f"Rollback failed for workflow {workflow_id}: {str(rollback_error)}")
```

### Error Classification & Response

#### Agent Processing Errors
```json
{
  "error_types": {
    "parsing_errors": {
      "json_decode_error": "Invalid JSON response from agent",
      "response_format_error": "Agent response doesn't match expected format",
      "timeout_error": "Agent response timeout"
    },
    "validation_errors": {
      "quality_threshold_error": "Output quality below acceptable threshold",
      "consistency_error": "Cross-agent output inconsistency",
      "confidence_error": "Confidence scores below minimum requirements"
    },
    "workflow_errors": {
      "agent_communication_error": "Failed agent-to-agent communication",
      "orchestration_error": "Workflow orchestration failure",
      "resource_error": "Insufficient resources for processing"
    }
  }
}
```

#### Recovery Strategies
```python
def _process_single_agent_result(self, response: Any, agent: BaseAutoGenAgent):
    try:
        # Handle markdown-wrapped JSON responses
        content_to_parse = response_content.strip()
        
        # Remove markdown code blocks
        if content_to_parse.startswith('```json'):
            content_to_parse = content_to_parse[7:-3].strip()
        
        # Parse JSON response
        parsed_response = json.loads(content_to_parse)
        result_data = parsed_response
        
    except json.JSONDecodeError as e:
        logger.warning(f"Failed to parse JSON response from {agent.name}: {str(e)}")
        # Fallback to raw response with error indication
        result_data = {"response": response_content, "parse_error": str(e)}
```

---

## 🔄 Complete Agent Workflow Integration

### End-to-End Workflow Execution

```mermaid
graph TD
    A["🚀 Workflow Request"] --> B["📋 Workflow Orchestrator"]
    B --> C["🔄 Agent Context Setup"]
    C --> D{"🎯 Workflow Type?"}
    
    D -->|full| E["📝 Summarization Agent"]
    D -->|summarization| E
    D -->|entity_extraction| F["🏷️ Entity Agent"]
    D -->|qa| G["❓ Q&A Agent"]
    
    E --> H["📊 Entity Agent"]
    H --> I["❓ Q&A Agent"]
    I --> J["✅ Validation Agent"]
    
    F --> J
    G --> J
    
    J --> K{"🔍 Quality Check"}
    K -->|Pass| L["📈 Metrics Storage"]
    K -->|Fail| M["🔄 Rollback Process"]
    
    M --> N["🛠️ Error Recovery"]
    N --> O{"🔁 Retry?"}
    O -->|Yes| B
    O -->|No| P["❌ Manual Intervention"]
    
    L --> Q["✅ Workflow Complete"]
    P --> Q
    
    style A fill:#e1f5fe
    style J fill:#f3e5f5
    style K fill:#fff3e0
    style Q fill:#e8f5e8
```

### Workflow Types & Execution Patterns

#### Available Workflow Types
```python
# API endpoints support multiple workflow types
workflow_types = {
    "full": "Complete processing with all agents",
    "summarization": "Summarization agents only", 
    "entity_extraction": "Entity extraction and tagging",
    "qa": "Question answering (requires question in context)",
    "content_review": "Content review and analysis",
    "security_review": "Security and compliance checks",
    "performance_analysis": "Performance metrics and optimization",
    "critic_analysis": "Cross-agent disagreement analysis"
}
```

#### Sequential Agent Execution
```python
async def _execute_full_workflow(self, document: Document, workflow_id: str):
    agent_results = {}
    
    # 1. Summarization
    summarization_result = await self._execute_summarization_workflow(document, workflow_id, context)
    agent_results["summarization_agent"] = summarization_result.get("agent_results", {})
    
    # 2. Entity extraction  
    entity_result = await self._execute_entity_workflow(document, workflow_id, context)
    agent_results["entity_agent"] = entity_result.get("agent_results", {})
    
    # 3. Validation
    validation_result = await self._validate_workflow_results({
        "agent_results": agent_results
    }, document, workflow_id)
    agent_results["validation_agent"] = {"result_data": validation_result}
```

### Performance Monitoring & Metrics

#### Workflow Performance Tracking
```python
async def _store_workflow_metrics(self, workflow_id: str, workflow_type: str, result: Dict[str, Any]):
    performance_metrics = {
        "execution_time": execution_time,
        "workflow_type": workflow_type,
        "document_id": str(document.id),
        "agent_results_count": len(result.get("agent_results", {})),
        "validation_passed": not result.get("validation", {}).get("rollback_decision", False)
    }
    
    self.metrics_storage.store_performance_metrics(workflow_id, performance_metrics)
```

#### Quality Metrics & Analytics
```json
{
  "performance_summary": {
    "total_workflows": 1250,
    "success_rate": 0.94,
    "average_execution_time": 12.5,
    "agent_performance": {
      "summarization_agent": {"success_rate": 0.96, "avg_time": 4.2},
      "entity_agent": {"success_rate": 0.92, "avg_time": 3.8},
      "qa_agent": {"success_rate": 0.89, "avg_time": 5.1}
    },
    "rollback_frequency": 0.06,
    "common_error_types": ["timeout", "json_parse_error", "quality_threshold"]
  }
}
```

---

## 🚀 Getting Started with Milestone 3

### Quick Start Guide

1. **Initialize Workflow Orchestrator:**
   ```python
   from services.agents.workflow_orchestrator import WorkflowOrchestrator
   orchestrator = WorkflowOrchestrator(config={
       "summarization": {"temperature": 0.3},
       "entity": {"confidence_threshold": 0.7},
       "qa": {"semantic_search": True}
   })
   ```

2. **Execute Document Workflow:**
   ```bash
   curl -X POST "http://localhost:8000/documents/{doc_id}/workflows" \
   -H "Content-Type: application/json" \
   -d '{"workflow_type": "full", "context": {}}'
   ```

3. **Ask Questions:**
   ```bash
   curl -X POST "http://localhost:8000/documents/{doc_id}/qa" \
   -H "Content-Type: application/json" \
   -d '{"question": "What are the key findings?", "context": {}}'
   ```

4. **Monitor Workflow Status:**
   ```bash
   curl -X GET "http://localhost:8000/workflows/{workflow_id}/status"
   ```

### Configuration Options

```python
# Agent configuration examples
config = {
    "summarization": {
        "temperature": 0.3,
        "max_length": 7000,
        "chunk_overlap": 200
    },
    "entity": {
        "confidence_threshold": 0.7,
        "max_entities_per_section": 50,
        "relationship_detection": True
    },
    "qa": {
        "semantic_search": True,
        "top_k_chunks": 3,
        "min_similarity": 0.3
    },
    "validation": {
        "quality_thresholds": {
            "summary_accuracy": 0.8,
            "entity_confidence": 0.7,
            "qa_confidence": 0.75
        }
    }
}
```

---

## Milestone 4: Test Generation & Critic Workflow - Deep Dive

This section provides a comprehensive overview of Milestone 4's implementation, detailing the complete test generation framework, critic workflow systems, content & security review agents, performance analysis, and comprehensive error handling mechanisms.

### 🎯 Overview

Milestone 4 implements a sophisticated testing and quality assurance framework with the following core components:

1. **Automated Test Coverage & Flow** - Comprehensive unit, integration, and performance tests
2. **Content & Security Review** - Intelligent bias detection, completeness analysis, and security compliance
3. **Performance & Critic Feedback** - Performance monitoring and cross-agent disagreement tracking
4. **Error & Exception Testing** - Robust edge case handling and failure scenario testing

### 🧪 Test Architecture Overview

```
Test Framework
├── Unit Tests
│   ├── Parsing Module Tests (PDF, DOCX, HTML, TXT)
│   ├── Summarization Agent Tests (Section/Document/Corpus)
│   └── Q&A Module Tests (Semantic Search, Context Analysis)
├── Integration Tests
│   ├── End-to-End Workflow Tests
│   ├── Agent Communication Tests
│   └── API Endpoint Tests
├── Performance Tests
│   ├── Load Testing (Document Processing)
│   ├── Stress Testing (Concurrent Workflows)
│   └── Resource Usage Monitoring
└── Error & Exception Tests
    ├── Parsing Failure Tests
    ├── Ambiguous Content Handling
    └── Q&A Edge Case Tests
```

---

## 🔬 1. Automated Test Coverage & Flow

### Test Suite Architecture

The system implements a comprehensive test framework with multiple testing layers:

#### Core Test Files Structure
```
project/
├── test_workflows.py          # Main workflow integration tests
├── test_langchain_integration.py  # LangChain component tests
├── services/
│   └── agents/
│       └── tests/            # Agent-specific unit tests
└── data/
    └── test_documents/       # Test document fixtures
```

### Unit Testing Framework

#### Parsing Module Tests
```python
# test_langchain_integration.py
async def test_langchain_parsers():
    """Test LangChain parsers for different document types."""
    from services.langchain_parsers import LangChainParserFactory
    
    # Test PDF parser
    pdf_parser = LangChainParserFactory.get_parser_for_type("application/pdf")
    assert pdf_parser is not None
    
    # Test DOCX parser
    docx_parser = LangChainParserFactory.get_parser_for_type("application/vnd.openxmlformats-officedocument.wordprocessingml.document")
    assert docx_parser is not None
    
    # Test HTML parser
    html_parser = LangChainParserFactory.get_parser_for_type("text/html")
    assert html_parser is not None
    
    print("[OK] All LangChain parsers are working correctly")
    return True
```

#### Summarization Agent Tests
```python
# Agent unit testing framework
class TestSummarizationAgent:
    """Unit tests for SummarizationAgent."""
    
    def test_section_level_summarization(self):
        """Test section-level summarization functionality."""
        agent = SummarizationAgent()
        
        test_content = "This is a test section about machine learning algorithms..."
        prompt = agent.generate_summary_prompt(test_content, "section")
        
        assert "section_summary" in prompt
        assert "key_points" in prompt
        assert "entities" in prompt
    
    def test_document_level_summarization(self):
        """Test document-level summarization functionality."""
        agent = SummarizationAgent()
        
        test_content = "Complete document content for testing..."
        prompt = agent.generate_summary_prompt(test_content, "document")
        
        assert "summary" in prompt
        assert "main_topics" in prompt
        assert "document_type" in prompt
    
    def test_corpus_level_summarization(self):
        """Test corpus-level summarization functionality."""
        agent = SummarizationAgent()
        
        test_content = "Multiple documents aggregated content..."
        prompt = agent.generate_summary_prompt(test_content, "corpus")
        
        assert "corpus_summary" in prompt
        assert "common_themes" in prompt
        assert "document_relationships" in prompt
```

#### Q&A Module Tests
```python
class TestQAAgent:
    """Unit tests for QAAgent."""
    
    async def test_semantic_search_functionality(self):
        """Test semantic search in Q&A processing."""
        agent = QAAgent()
        
        test_content = "AI and machine learning are transforming industries..."
        question = "What technologies are mentioned?"
        
        relevant_content = await agent._find_relevant_content_semantic(question, test_content)
        assert len(relevant_content) > 0
    
    def test_qa_prompt_generation(self):
        """Test Q&A prompt generation with context."""
        agent = QAAgent()
        
        context = {
            "entities": [{"text": "AI", "type": "TECHNOLOGY"}],
            "section_summaries": ["Section 1", "Section 2"]
        }
        
        prompt = agent.generate_qa_prompt("test content", "test question", context)
        assert "Answer question" in prompt
        assert "Relevant entities" in prompt
```

### Integration Testing Framework

#### End-to-End Workflow Tests
```python
# test_workflows.py
def test_workflow(doc_id, workflow_type, context=None):
    """Test a specific workflow type end-to-end."""
    print(f"Testing {workflow_type} workflow...")
    
    try:
        response = requests.post(
            f"{BASE_URL}/documents/{doc_id}/workflows",
            json={
                "workflow_type": workflow_type,
                "context": context or {}
            },
            timeout=60
        )
        
        if response.status_code == 200:
            result = response.json()
            workflow_id = result.get("workflow_id", "unknown")
            status = result.get("status", "unknown")
            
            # Validate workflow completion
            assert status in ["completed", "failed"]
            
            # Check execution results
            if "execution_results" in result:
                exec_results = result["execution_results"]
                successful_agents = sum(
                    1 for r in exec_results.values() 
                    if hasattr(r, 'get') and r.get('status') == 'completed'
                )
                total_agents = len(exec_results)
                success_rate = successful_agents / total_agents if total_agents > 0 else 0
                
                # Assert minimum success rate
                assert success_rate >= 0.7, f"Success rate too low: {success_rate}"
            
            return True, result
        else:
            return False, None
            
    except Exception as e:
        print(f"Workflow test failed: {str(e)}")
        return False, None
```

#### Agent Communication Tests
```python
class TestAgentCommunication:
    """Test inter-agent communication and coordination."""
    
    async def test_agent_workflow_coordination(self):
        """Test coordination between multiple agents."""
        orchestrator = WorkflowOrchestrator()
        
        # Mock document
        document = create_test_document()
        
        # Execute full workflow
        result = await orchestrator.execute_document_workflow(
            document=document,
            workflow_type="full"
        )
        
        # Verify agent coordination
        assert "agent_results" in result
        agent_results = result["agent_results"]
        
        # Check that multiple agents executed
        assert len(agent_results) >= 2
        
        # Verify agents communicated successfully
        for agent_name, agent_result in agent_results.items():
            assert agent_result.get("status") == "completed"
```

### Performance Testing Framework

#### Load Testing Implementation
```python
class TestPerformanceLoad:
    """Performance and load testing for document processing."""
    
    async def test_concurrent_document_processing(self):
        """Test system performance under concurrent load."""
        import asyncio
        
        # Create multiple test documents
        test_documents = [create_test_document(f"test_doc_{i}") for i in range(10)]
        
        # Process documents concurrently
        start_time = time.time()
        
        tasks = [
            process_document_workflow(doc, "summarization")
            for doc in test_documents
        ]
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        end_time = time.time()
        execution_time = end_time - start_time
        
        # Performance assertions
        assert execution_time < 60, f"Processing took too long: {execution_time}s"
        
        # Check success rate
        successful_results = [r for r in results if not isinstance(r, Exception)]
        success_rate = len(successful_results) / len(results)
        assert success_rate >= 0.8, f"Success rate too low: {success_rate}"
    
    def test_memory_usage_monitoring(self):
        """Test memory usage during document processing."""
        import psutil
        import os
        
        process = psutil.Process(os.getpid())
        initial_memory = process.memory_info().rss / 1024 / 1024  # MB
        
        # Process large document
        large_document = create_large_test_document()
        result = process_document_workflow(large_document, "full")
        
        final_memory = process.memory_info().rss / 1024 / 1024  # MB
        memory_increase = final_memory - initial_memory
        
        # Memory usage assertions
        assert memory_increase < 500, f"Memory usage too high: {memory_increase}MB"
        
    def test_api_response_times(self):
        """Test API endpoint response times."""
        endpoints_to_test = [
            ("/health", "GET"),
            ("/documents", "GET"),
            ("/orchestrator/info", "GET")
        ]
        
        for endpoint, method in endpoints_to_test:
            start_time = time.time()
            
            if method == "GET":
                response = requests.get(f"{BASE_URL}{endpoint}")
            elif method == "POST":
                response = requests.post(f"{BASE_URL}{endpoint}", json={})
            
            end_time = time.time()
            response_time = end_time - start_time
            
            # Response time assertions
            assert response_time < 5.0, f"Endpoint {endpoint} too slow: {response_time}s"
            assert response.status_code in [200, 201, 400, 404], f"Unexpected status: {response.status_code}"
```

---

## 🛡️ 2. Content & Security Review

### Content Review Agent Implementation

The `ContentReviewAgent` provides comprehensive content analysis with bias detection and quality assessment:

#### Bias Detection Framework
```python
# services/agents/content_review_agent.py
class ContentReviewAgent(BaseAutoGenAgent):
    """Agent for content review, bias detection, and completeness analysis."""
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.bias_patterns = {
            "gender_bias": [
                r"\b(he|him|his)\b.*\b(engineer|doctor|scientist|leader)\b",
                r"\b(she|her|hers)\b.*\b(nurse|teacher|secretary|assistant)\b"
            ],
            "racial_bias": [
                r"\b(black|white|asian|hispanic)\b.*\b(criminal|thug|terrorist)\b"
            ],
            "cultural_bias": [
                r"\b(western|eastern)\b.*\b(superior|inferior|advanced|backward)\b"
            ],
            "political_bias": [
                r"\b(liberal|conservative|left|right)\b.*\b(extreme|radical|fanatic)\b"
            ]
        }
```

#### Content Quality Assessment
```python
def assess_content_completeness(self, content: str, expected_elements: Optional[List[str]] = None):
    """Assess content completeness based on expected elements."""
    if not expected_elements:
        expected_elements = ["introduction", "main_content", "conclusion", "examples", "context"]
    
    completeness_scores = {}
    for element in expected_elements:
        if element.lower() in content.lower():
            completeness_scores[element] = 1.0
        else:
            completeness_scores[element] = 0.0
    
    return {
        "expected_elements": expected_elements,
        "completeness_scores": completeness_scores,
        "overall_completeness": sum(completeness_scores.values()) / len(completeness_scores)
    }
```

#### Readability Analysis
```python
def calculate_readability_score(self, content: str) -> Dict[str, Any]:
    """Calculate basic readability metrics."""
    sentences = re.split(r'[.!?]+', content)
    words = re.findall(r'\b\w+\b', content)
    
    avg_sentence_length = len(words) / len(sentences)
    avg_word_length = sum(len(word) for word in words) / len(words)
    
    # Simple readability score (0-1, higher is more readable)
    readability_score = max(0, min(1, 1 - (avg_sentence_length - 10) / 20 - (avg_word_length - 4) / 10))
    
    return {
        "score": readability_score,
        "level": "easy" if readability_score > 0.8 else "intermediate",
        "avg_sentence_length": avg_sentence_length,
        "avg_word_length": avg_word_length
    }
```

### Security Review Agent Implementation

The `SecurityAgent` provides comprehensive security analysis and compliance checking:

#### PII Detection Framework
```python
# services/agents/security_agent.py
class SecurityAgent(BaseAutoGenAgent):
    """Agent for security review, sensitive data detection, and compliance analysis."""
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.pii_patterns = {
            "ssn": r"\b\d{3}-\d{2}-\d{4}\b",
            "credit_card": r"\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b",
            "email": r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b",
            "phone": r"\b\(?\d{3}\)?[\s.-]?\d{3}[\s.-]?\d{4}\b",
            "ip_address": r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"
        }
        
        self.compliance_frameworks = {
            "gdpr": ["personal_data", "consent", "right_to_be_forgotten"],
            "ccpa": ["personal_information", "sale_of_data", "opt_out"],
            "hipaa": ["health_information", "protected_health", "medical_records"]
        }
```

#### Security Risk Assessment
```python
def assess_security_risk(self, content: str) -> Dict[str, Any]:
    """Assess overall security risk of content."""
    pii_detected = self.detect_pii(content)
    sensitive_data = self.detect_sensitive_data(content)
    compliance_issues = self.check_compliance(content)
    
    # Calculate risk score
    risk_factors = []
    if pii_detected["high_risk_count"] > 0:
        risk_factors.append("high_risk_pii")
    if sensitive_data["financial_data"]["detected"]:
        risk_factors.append("financial_data")
    if compliance_issues["violations"]:
        risk_factors.append("compliance_violations")
    
    risk_level = "high" if len(risk_factors) > 2 else "medium" if len(risk_factors) > 0 else "low"
    
    return {
        "risk_level": risk_level,
        "risk_factors": risk_factors,
        "pii_summary": pii_detected,
        "sensitive_data_summary": sensitive_data,
        "compliance_summary": compliance_issues,
        "recommendations": self.generate_security_recommendations(risk_factors)
    }
```

### Content & Security Review Workflow

#### Automated Review Process
```python
# services/agents/workflow_orchestrator.py
async def _execute_content_review_workflow(self, document: Document, workflow_id: str):
    """Execute content review workflow for bias detection and completeness analysis."""
    
    document_content = self.content_review_agent.get_document_content(max_length=8000)
    content_type = context.get("content_type", "general") if context else "general"
    prompt = self.content_review_agent.generate_content_review_prompt(document_content, content_type)
    
    response = await asyncio.to_thread(
        self.user_proxy.initiate_chat,
        self.content_review_agent,
        message=prompt
    )
    
    return self._process_single_agent_result(
        response, self.content_review_agent, workflow_id, document, "content_review"
    )

async def _execute_security_review_workflow(self, document: Document, workflow_id: str):
    """Execute security review workflow for sensitive data detection and compliance checks."""
    
    document_content = self.security_agent.get_document_content(max_length=8000)
    content_type = context.get("content_type", "general") if context else "general"
    prompt = self.security_agent.generate_security_review_prompt(document_content, content_type)
    
    response = await asyncio.to_thread(
        self.user_proxy.initiate_chat,
        self.security_agent,
        message=prompt
    )
    
    return self._process_single_agent_result(
        response, self.security_agent, workflow_id, document, "security_review"
    )
```

---

## 📊 3. Performance & Critic Feedback

### Performance Analysis Agent

The `PerformanceAgent` provides comprehensive performance monitoring and optimization recommendations:

#### Performance Metrics Tracking
```python
# services/agents/performance_agent.py
class PerformanceAgent(BaseAutoGenAgent):
    """Agent for performance analysis, metrics tracking, and optimization recommendations."""
    
    def track_execution_metrics(self, workflow_id: str, agent_name: str, start_time: float, end_time: float):
        """Track execution metrics for an agent or workflow."""
        execution_time = end_time - start_time
        
        metrics = {
            "workflow_id": workflow_id,
            "agent_name": agent_name,
            "execution_time": execution_time,
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "performance_score": self.calculate_performance_score({"execution_time": execution_time})
        }
        
        self.performance_history.append(metrics)
        return metrics
```

#### Performance Bottleneck Detection
```python
def identify_bottlenecks(self, metrics_data: Dict[str, Any]) -> List[Dict[str, Any]]:
    """Identify performance bottlenecks from metrics data."""
    bottlenecks = []
    
    # Check execution time bottlenecks
    execution_time = metrics_data.get("execution_time", 0)
    if execution_time > self.performance_thresholds["execution_time"]["poor"]:
        bottlenecks.append({
            "component": "execution_time",
            "issue": "slow_execution",
            "impact": "high",
            "current_value": execution_time,
            "recommendation": "optimize_algorithm_or_increase_resources"
        })
    
    # Check memory usage bottlenecks
    memory_usage = metrics_data.get("memory_usage", {}).get("peak", 0)
    if memory_usage > self.performance_thresholds["memory_usage"]["poor"]:
        bottlenecks.append({
            "component": "memory_usage",
            "issue": "high_memory_consumption",
            "impact": "medium",
            "recommendation": "optimize_memory_usage_or_increase_available_memory"
        })
    
    return bottlenecks
```

### Critic Agent & Disagreement Tracking

The `CriticAgent` analyzes conflicts and disagreements between agent outputs:

#### Conflict Analysis Framework
```python
# services/agents/critic_agent.py
class CriticAgent(BaseAutoGenAgent):
    """Agent for tracking disagreements, conflicts, and providing critic feedback."""
    
    def generate_critic_analysis_prompt(self, agent_results: Dict[str, Any], document_content: str):
        """Generate prompt for analyzing disagreements between agents."""
        results_summary = []
        for agent_name, result in agent_results.items():
            results_summary.append(f"{agent_name}: {json.dumps(result, indent=2)}")
        
        results_text = "\n\n".join(results_summary)
        
        return f"""Analyze disagreements between agent outputs. Return ONLY JSON:
        
        Document: {document_content}
        Agent Results: {results_text}
        
        Identify conflicts, assess severity, determine reliability, and provide reconciliation strategies.
        """
```

#### Disagreement Tracking System
```python
def track_disagreement(self, workflow_id: str, agent_results: Dict[str, Any], conflict_analysis: Dict[str, Any]):
    """Track disagreement between agents for a specific workflow."""
    disagreement_record = {
        "workflow_id": workflow_id,
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "agent_results": agent_results,
        "conflict_analysis": conflict_analysis,
        "total_conflicts": conflict_analysis.get("disagreement_tracking", {}).get("total_conflicts", 0),
        "consistency_score": conflict_analysis.get("overall_consistency_score", 0.0)
    }
    
    self.disagreement_history.append(disagreement_record)
    self._update_agent_reliability(conflict_analysis)
    
    return disagreement_record
```

#### Agent Reliability Scoring
```python
def _update_agent_reliability(self, conflict_analysis: Dict[str, Any]):
    """Update agent reliability scores based on conflict analysis."""
    reliability_ranking = conflict_analysis.get("reliability_ranking", [])
    
    for ranking in reliability_ranking:
        agent_name = ranking.get("agent", "unknown")
        reliability_score = ranking.get("reliability_score", 0.5)
        
        if agent_name not in self.agent_reliability:
            self.agent_reliability[agent_name] = []
        
        self.agent_reliability[agent_name].append(reliability_score)
        
        # Keep only last 100 scores per agent
        if len(self.agent_reliability[agent_name]) > 100:
            self.agent_reliability[agent_name] = self.agent_reliability[agent_name][-100:]
```

### Metrics Storage & Analytics

#### Comprehensive Metrics Storage
```python
# services/metrics_storage.py
class MetricsStorage:
    """Storage system for performance metrics and critic feedback data."""
    
    def store_performance_metrics(self, workflow_id: str, metrics: Dict[str, Any]) -> bool:
        """Store performance metrics for a workflow."""
        try:
            with open(self.performance_file, 'r') as f:
                data = json.load(f)
            
            metrics_entry = {
                "workflow_id": workflow_id,
                "timestamp": datetime.now(timezone.utc).isoformat(),
                "metrics": metrics
            }
            
            data["metrics"].append(metrics_entry)
            
            # Keep only last 10000 entries
            if len(data["metrics"]) > 10000:
                data["metrics"] = data["metrics"][-10000:]
            
            with open(self.performance_file, 'w') as f:
                json.dump(data, f, indent=2)
            
            return True
        except Exception as e:
            print(f"Error storing performance metrics: {e}")
            return False
```

#### Analytics & Reporting
```python
def get_performance_summary(self, time_window_hours: int = 24) -> Dict[str, Any]:
    """Get performance summary for specified time window."""
    try:
        with open(self.performance_file, 'r') as f:
            data = json.load(f)
        
        # Filter by time window
        cutoff_time = datetime.now(timezone.utc) - timedelta(hours=time_window_hours)
        recent_metrics = [
            m for m in data["metrics"]
            if datetime.fromisoformat(m["timestamp"]) >= cutoff_time
        ]
        
        if not recent_metrics:
            return {"error": "No recent metrics available"}
        
        # Calculate summary statistics
        execution_times = [m["metrics"].get("execution_time", 0) for m in recent_metrics]
        success_rates = [m["metrics"].get("validation_passed", False) for m in recent_metrics]
        
        return {
            "time_window_hours": time_window_hours,
            "total_workflows": len(recent_metrics),
            "avg_execution_time": sum(execution_times) / len(execution_times),
            "success_rate": sum(success_rates) / len(success_rates),
            "performance_trend": self._calculate_trend(execution_times),
            "bottlenecks_identified": self._identify_common_bottlenecks(recent_metrics)
        }
    except Exception as e:
        return {"error": f"Failed to generate performance summary: {str(e)}"}
```

---

## 🚨 4. Error & Exception Testing

### Comprehensive Error Testing Framework

#### Parsing Failure Tests
```python
class TestParsingFailures:
    """Test error handling in document parsing."""
    
    def test_corrupted_pdf_handling(self):
        """Test handling of corrupted PDF files."""
        corrupted_pdf_path = create_corrupted_pdf()
        
        try:
            parser = LangChainPDFParser()
            result = await parser.parse(corrupted_pdf_path)
            
            # Should handle gracefully
            assert result is not None
            assert "error" in result or len(result) == 0
            
        except Exception as e:
            # Should not raise unhandled exceptions
            assert "Expected error type" in str(type(e))
    
    def test_unsupported_file_format(self):
        """Test handling of unsupported file formats."""
        unsupported_file_path = create_unsupported_file()
        
        with pytest.raises(ValueError, match="Unsupported content type"):
            parser = LangChainParserFactory.get_parser_for_type("application/unknown")
    
    def test_empty_document_handling(self):
        """Test handling of empty documents."""
        empty_doc_path = create_empty_document()
        
        parser = LangChainTextParser()
        result = await parser.parse(empty_doc_path)
        
        assert isinstance(result, list)
        assert len(result) == 0 or result[0].content == ""
    
    def test_large_document_handling(self):
        """Test handling of extremely large documents."""
        large_doc_path = create_large_document(size_mb=100)
        
        parser = LangChainTextParser()
        
        # Should handle without memory errors
        start_memory = get_memory_usage()
        result = await parser.parse(large_doc_path)
        end_memory = get_memory_usage()
        
        memory_increase = end_memory - start_memory
        assert memory_increase < 500  # MB threshold
```

#### Ambiguous Content Handling Tests
```python
class TestAmbiguousContent:
    """Test handling of ambiguous and edge case content."""
    
    def test_ambiguous_entity_extraction(self):
        """Test entity extraction with ambiguous content."""
        ambiguous_content = """
        Apple released a new product. 
        John Apple works at the company.
        They ate an apple for lunch.
        """
        
        entity_agent = EntityAgent()
        prompt = entity_agent.generate_entity_prompt(ambiguous_content)
        
        # Should handle ambiguity gracefully
        assert "confidence" in prompt.lower()
        assert "ambiguous" in prompt.lower() or "uncertain" in prompt.lower()
    
    def test_multilingual_content(self):
        """Test handling of multilingual content."""
        multilingual_content = """
        Hello world. 
        Bonjour le monde. 
        こんにちは世界。
        مرحبا بالعالم
        """
        
        summarization_agent = SummarizationAgent()
        prompt = summarization_agent.generate_summary_prompt(multilingual_content)
        
        # Should handle without errors
        assert len(prompt) > 0
        assert "JSON" in prompt
    
    def test_mixed_format_content(self):
        """Test handling of mixed format content (tables, lists, code)."""
        mixed_content = """
        # Header
        
        Regular text paragraph.
        
        | Column 1 | Column 2 |
        |----------|----------|
        | Data 1   | Data 2   |
        
        ```python
        def hello():
            print("Hello")
        ```
        
        - List item 1
        - List item 2
        """
        
        qa_agent = QAAgent()
        question = "What programming language is mentioned?"
        
        prompt = await qa_agent.generate_qa_prompt(mixed_content, question)
        
        # Should handle structured content
        assert len(prompt) > 0
        assert "python" in prompt.lower()
```

#### Q&A Edge Case Tests
```python
class TestQAEdgeCases:
    """Test Q&A agent with edge cases and failure scenarios."""
    
    async def test_unanswerable_questions(self):
        """Test handling of questions that cannot be answered."""
        qa_agent = QAAgent()
        
        document_content = "This document discusses weather patterns in Europe."
        unanswerable_question = "What is the capital of Mars?"
        
        prompt = await qa_agent.generate_qa_prompt(document_content, unanswerable_question)
        
        # Should indicate when questions cannot be answered
        assert "cannot be answered" in prompt.lower() or "not available" in prompt.lower()
    
    async def test_contradictory_information(self):
        """Test handling of contradictory information in documents."""
        contradictory_content = """
        The meeting is scheduled for Monday at 2 PM.
        Update: The meeting has been moved to Tuesday at 3 PM.
        Final notice: The meeting will be held on Wednesday at 1 PM.
        """
        
        qa_agent = QAAgent()
        question = "When is the meeting scheduled?"
        
        prompt = await qa_agent.generate_qa_prompt(contradictory_content, question)
        
        # Should acknowledge contradictions
        assert "contradiction" in prompt.lower() or "conflicting" in prompt.lower()
    
    async def test_context_overflow(self):
        """Test handling of context that exceeds token limits."""
        # Create very long content
        long_content = "This is a test sentence. " * 10000
        
        qa_agent = QAAgent()
        question = "What is this document about?"
        
        # Should handle gracefully without errors
        try:
            prompt = await qa_agent.generate_qa_prompt(long_content, question)
            assert len(prompt) > 0
        except Exception as e:
            # Should be a handled exception, not a system crash
            assert "context" in str(e).lower() or "length" in str(e).lower()
```

### Exception Handling Test Framework

#### Workflow Error Recovery Tests
```python
class TestWorkflowErrorRecovery:
    """Test error recovery mechanisms in workflows."""
    
    async def test_agent_timeout_recovery(self):
        """Test recovery from agent timeout errors."""
        class TimeoutAgent(BaseAutoGenAgent):
            async def process(self, *args, **kwargs):
                await asyncio.sleep(100)  # Simulate timeout
        
        orchestrator = WorkflowOrchestrator()
        orchestrator.timeout_agent = TimeoutAgent("timeout_agent", "test message")
        
        document = create_test_document()
        
        # Should handle timeout gracefully
        result = await orchestrator.execute_document_workflow(
            document=document,
            workflow_type="test_timeout"
        )
        
        assert result["status"] == "failed"
        assert "timeout" in result.get("error", "").lower()
    
    async def test_rollback_mechanism(self):
        """Test automatic rollback mechanisms."""
        orchestrator = WorkflowOrchestrator()
        document = create_test_document()
        
        # Simulate validation failure
        with patch.object(orchestrator, '_validate_workflow_results') as mock_validate:
            mock_validate.return_value = {
                "rollback_decision": True,
                "rollback_reason": "Quality threshold not met"
            }
            
            result = await orchestrator.execute_document_workflow(
                document=document,
                workflow_type="full"
            )
            
            assert result.get("rollback_executed") is True
            assert "rollback_result" in result
    
    def test_json_parsing_error_recovery(self):
        """Test recovery from JSON parsing errors in agent responses."""
        class MalformedResponseAgent(BaseAutoGenAgent):
            def generate_response(self):
                return "This is not valid JSON { incomplete"
        
        orchestrator = WorkflowOrchestrator()
        
        # Should handle malformed JSON gracefully
        result = orchestrator._process_single_agent_result(
            response="Invalid JSON response",
            agent=MalformedResponseAgent("test", "test"),
            workflow_id="test",
            document=create_test_document(),
            workflow_type="test"
        )
        
        assert "parse_error" in result["agent_results"]["test"]["result_data"]
```

### Error Metrics & Monitoring

#### Error Tracking System
```python
class ErrorMetricsCollector:
    """Collect and analyze error metrics across the system."""
    
    def __init__(self):
        self.error_history: List[Dict[str, Any]] = []
        self.error_patterns: Dict[str, int] = {}
    
    def log_error(self, error_type: str, error_details: Dict[str, Any]):
        """Log an error occurrence with details."""
        error_entry = {
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "error_type": error_type,
            "details": error_details,
            "severity": self._assess_error_severity(error_type, error_details)
        }
        
        self.error_history.append(error_entry)
        
        # Update error patterns
        self.error_patterns[error_type] = self.error_patterns.get(error_type, 0) + 1
    
    def get_error_analysis(self, time_window_hours: int = 24) -> Dict[str, Any]:
        """Analyze error patterns and trends."""
        cutoff_time = datetime.now(timezone.utc) - timedelta(hours=time_window_hours)
        recent_errors = [
            e for e in self.error_history
            if datetime.fromisoformat(e["timestamp"]) >= cutoff_time
        ]
        
        if not recent_errors:
            return {"status": "healthy", "error_count": 0}
        
        error_counts = {}
        severity_counts = {"low": 0, "medium": 0, "high": 0, "critical": 0}
        
        for error in recent_errors:
            error_type = error["error_type"]
            severity = error["severity"]
            
            error_counts[error_type] = error_counts.get(error_type, 0) + 1
            severity_counts[severity] += 1
        
        return {
            "time_window_hours": time_window_hours,
            "total_errors": len(recent_errors),
            "error_types": error_counts,
            "severity_distribution": severity_counts,
            "error_rate": len(recent_errors) / time_window_hours,
            "most_common_errors": sorted(error_counts.items(), key=lambda x: x[1], reverse=True)[:5]
        }
```

---

## 🔄 Complete Testing & Quality Assurance Integration

### End-to-End Testing Workflow

```mermaid
graph TD
    A["🧪 Test Suite Execution"] --> B["📄 Unit Tests"]
    A --> C["🔗 Integration Tests"]
    A --> D["⚡ Performance Tests"]
    A --> E["🚨 Error Handling Tests"]
    
    B --> F["✅ Parsing Module Tests"]
    B --> G["✅ Agent Unit Tests"]
    B --> H["✅ Component Tests"]
    
    C --> I["🔄 Workflow Tests"]
    C --> J["🤝 Agent Communication Tests"]
    C --> K["🌐 API Endpoint Tests"]
    
    D --> L["📊 Load Testing"]
    D --> M["💾 Memory Testing"]
    D --> N["⏱️ Response Time Testing"]
    
    E --> O["💥 Failure Scenario Tests"]
    E --> P["🔄 Recovery Mechanism Tests"]
    E --> Q["📊 Error Analytics"]
    
    F --> R["📈 Test Results Analysis"]
    G --> R
    H --> R
    I --> R
    J --> R
    K --> R
    L --> R
    M --> R
    N --> R
    O --> R
    P --> R
    Q --> R
    
    R --> S["🛡️ Quality Gate Assessment"]
    S --> T["✅ Pass/Fail Decision"]
    T --> U["📋 Test Report Generation"]
    
    style A fill:#e1f5fe
    style S fill:#f3e5f5
    style T fill:#fff3e0
    style U fill:#e8f5e8
```

### Quality Gate Criteria

#### Automated Quality Thresholds
```python
class QualityGateAssessment:
    """Assess whether the system meets quality gates for release."""
    
    def __init__(self):
        self.quality_thresholds = {
            "test_coverage": {
                "unit_tests": 0.85,      # 85% unit test coverage
                "integration_tests": 0.75, # 75% integration coverage
                "performance_tests": 0.90   # 90% performance test pass rate
            },
            "performance": {
                "response_time": 5.0,     # Max 5 seconds
                "memory_usage": 1000,     # Max 1GB
                "success_rate": 0.95      # 95% success rate
            },
            "quality": {
                "validation_pass_rate": 0.90,  # 90% validation success
                "error_rate": 0.05,             # Max 5% error rate
                "critic_consistency": 0.85      # 85% critic consistency
            }
        }
    
    def assess_quality_gates(self, test_results: Dict[str, Any]) -> Dict[str, Any]:
        """Assess whether all quality gates are met."""
        gate_results = {}
        overall_pass = True
        
        # Test Coverage Assessment
        coverage_results = test_results.get("coverage", {})
        gate_results["test_coverage"] = {
            "unit_tests": coverage_results.get("unit", 0) >= self.quality_thresholds["test_coverage"]["unit_tests"],
            "integration_tests": coverage_results.get("integration", 0) >= self.quality_thresholds["test_coverage"]["integration_tests"],
            "performance_tests": coverage_results.get("performance", 0) >= self.quality_thresholds["test_coverage"]["performance_tests"]
        }
        
        # Performance Assessment
        performance_results = test_results.get("performance", {})
        gate_results["performance"] = {
            "response_time": performance_results.get("avg_response_time", float('inf')) <= self.quality_thresholds["performance"]["response_time"],
            "memory_usage": performance_results.get("peak_memory", float('inf')) <= self.quality_thresholds["performance"]["memory_usage"],
            "success_rate": performance_results.get("success_rate", 0) >= self.quality_thresholds["performance"]["success_rate"]
        }
        
        # Quality Assessment
        quality_results = test_results.get("quality", {})
        gate_results["quality"] = {
            "validation_pass_rate": quality_results.get("validation_pass_rate", 0) >= self.quality_thresholds["quality"]["validation_pass_rate"],
            "error_rate": quality_results.get("error_rate", 1) <= self.quality_thresholds["quality"]["error_rate"],
            "critic_consistency": quality_results.get("critic_consistency", 0) >= self.quality_thresholds["quality"]["critic_consistency"]
        }
        
        # Overall assessment
        for category, results in gate_results.items():
            if not all(results.values()):
                overall_pass = False
        
        return {
            "overall_pass": overall_pass,
            "gate_results": gate_results,
            "recommendations": self._generate_recommendations(gate_results)
        }
```

---

## 🚀 Getting Started with Milestone 4

### Quick Start Testing Guide

1. **Run Unit Tests:**
   ```bash
   python -m pytest services/agents/tests/ -v --coverage
   ```

2. **Execute Integration Tests:**
   ```bash
   python test_workflows.py
   python test_langchain_integration.py
   ```

3. **Performance Testing:**
   ```bash
   python -m pytest tests/performance/ --benchmark-only
   ```

4. **Content & Security Review:**
   ```bash
   curl -X POST "http://localhost:8000/documents/{doc_id}/workflows" \
   -H "Content-Type: application/json" \
   -d '{"workflow_type": "content_review", "context": {}}'
   
   curl -X POST "http://localhost:8000/documents/{doc_id}/workflows" \
   -H "Content-Type: application/json" \
   -d '{"workflow_type": "security_review", "context": {}}'
   ```

5. **Error Handling Tests:**
   ```bash
   python -m pytest tests/error_handling/ -v --capture=no
   ```

### Configuration Options

```python
# Test configuration examples
test_config = {
    "unit_tests": {
        "timeout": 30,
        "coverage_threshold": 0.85,
        "parallel_execution": True
    },
    "integration_tests": {
        "timeout": 120,
        "retry_attempts": 3,
        "test_data_cleanup": True
    },
    "performance_tests": {
        "load_test_duration": 300,  # seconds
        "concurrent_users": 50,
        "memory_threshold_mb": 1000
    },
    "error_tests": {
        "failure_injection": True,
        "recovery_timeout": 60,
        "error_rate_threshold": 0.05
    }
}
```

---

## Milestone 2: Requirements Analysis Agent - Deep Dive

This section provides a comprehensive overview of Milestone 2's implementation, detailing the complete flow for Requirements Analysis Agent functionality including source parsing, entity extraction, and human-in-the-loop feedback.

### 🎯 Overview

Milestone 2 implements a sophisticated Requirements Analysis Agent that processes documents through three major workflows:

1. **Source Parsing & Summary Generation** - Multi-format document parsing with structured summaries
2. **Entity Extraction & Analysis** - AI-powered entity identification with confidence scoring
3. **Human-in-the-Loop Feedback** - Interactive UI for reviewing and approving extracted content

### 📊 Architecture Flow Diagram

```
Document Upload → LangChain Parser → AutoGen Workflow → Entity/Summary Extraction → Human Review → Approval/Feedback
       ↓                ↓                    ↓                       ↓                    ↓              ↓
   File Storage → Content Sections → Agent Orchestration → Structured Data → Interactive UI → Backend Storage
```

---

## 🔄 1. Source Parsing & Summary Generation

### Document Type Support

The system supports multiple document formats through LangChain-based parsers:

- **PDF Documents** (`LangChainPDFParser`)
- **DOCX Files** (`LangChainDOCXParser`) 
- **HTML Content** (`LangChainHTMLParser`)
- **Plain Text** (`LangChainTextParser`)

### Parsing Workflow

#### Step 1: File Upload & Type Detection
```
POST /api/v1/upload
├── File validation (size, type)
├── Content-type detection
└── Secure storage in upload directory
```

#### Step 2: Parser Selection & Content Extraction
```python
# services/langchain_parsers.py
parser = LangChainParserFactory.get_parser_for_type(content_type)
metadata = await parser.extract_metadata(file_path)
sections = await parser.parse(file_path)
```

**Key Features:**
- **Chunking Strategy**: Configurable chunk size (1000) and overlap (200) for optimal processing
- **Section Awareness**: Documents split into logical sections with titles and metadata
- **Metadata Extraction**: Format-specific metadata extraction (page numbers, structure, etc.)

#### Step 3: Document Structuring
```python
# services/document_processor.py
doc.extra_data = {
    "sections": [{
        "title": section.title,
        "content": section.content,
        "section_type": section.section_type,
        "page_number": section.page_number,
        "metadata": section.metadata
    } for section in sections]
}
```

### Summary Generation Process

#### AutoGen Summarization Agent
```python
# services/agents/summarization_agent.py
class SummarizationAgent(BaseAutoGenAgent):
    - Creates document-level summaries
    - Extracts key points and themes
    - Identifies important concepts
    - Maintains factual accuracy
```

#### Workflow Execution
```python
# services/agents/workflow_orchestrator.py
workflow_result = await self.autogen_orchestrator.execute_document_workflow(
    document=doc,
    workflow_type="full"  # or "summarization"
)
```

**Output Structure:**
```json
{
  "summary": "Main document summary",
  "key_points": ["point1", "point2", "point3"],
  "entities_mentioned": ["entity1", "entity2"],
  "main_topics": ["topic1", "topic2"],
  "document_type": "report/contract/etc"
}
```

---

## 🏷️ 2. Entity Extraction & Analysis

### Entity Types Supported

The system extracts and categorizes multiple entity types:

```python
# models/entity.py
class EntityType(str, Enum):
    PERSON = "PERSON"           # People names
    ORG = "ORG"                # Organizations
    GPE = "GPE"                # Geopolitical entities
    LOCATION = "LOCATION"       # Locations
    DATE = "DATE"              # Dates and times
    MONEY = "MONEY"            # Monetary amounts
    PRODUCT = "PRODUCT"        # Products and services
    EVENT = "EVENT"            # Events
    LAW = "LAW"                # Legal references
    MISC = "MISC"              # Miscellaneous entities
```

### Entity Extraction Workflow

#### Step 1: AutoGen Entity Agent Processing
```python
# services/agents/entity_agent.py
class EntityAgent(BaseAutoGenAgent):
    - Extracts named entities with confidence scores
    - Categorizes entities by type
    - Identifies entity relationships
    - Validates extraction quality
```

#### Step 2: LLM-Powered Analysis
```python
# Entity extraction prompt generation
prompt = self.generate_entity_prompt(document_content, entity_types)

# AutoGen workflow execution
workflow_result = await autogen_orchestrator.execute_document_workflow(
    document=temp_doc,
    workflow_type="entity_extraction"
)
```

#### Step 3: Structured Entity Output
```json
{
  "entities": [
    {
      "text": "John Smith",
      "type": "PERSON",
      "confidence": 0.95,
      "start_pos": 125,
      "end_pos": 135,
      "context": "surrounding text context",
      "metadata": {
        "section": "Introduction",
        "page": 1
      }
    }
  ],
  "entity_relationships": [
    {
      "entity1": "John Smith",
      "entity2": "Acme Corp",
      "relationship": "works_for",
      "confidence": 0.87
    }
  ],
  "entity_categories": {
    "people": 5,
    "organizations": 3,
    "locations": 2
  },
  "validation_results": {
    "total_extracted": 10,
    "high_confidence": 8,
    "needs_review": 2
  }
}
```

### Entity Quality Assessment

#### Confidence Scoring
- **High Confidence (0.8-1.0)**: Well-recognized entities with clear context
- **Medium Confidence (0.5-0.79)**: Probable entities requiring verification
- **Low Confidence (0.0-0.49)**: Ambiguous entities flagged for human review

#### Validation Metrics
```python
# services/agents/validation_agent.py
validation_result = await self._validate_workflow_results(result, document, workflow_id)
```

---

## 👥 3. Human-in-the-Loop Feedback

### Interactive Feedback UI

The system provides a comprehensive Streamlit-based interface for human review and approval:

#### Frontend Structure
```
frontend/
├── app.py              # Main Streamlit application
└── entity_editor.py    # Specialized editing components
```

### Feedback Workflow Components

#### 1. Entity Editor (`EntityEditor` class)
**Features:**
- **Visual Entity Review**: Tabular display of extracted entities with metadata
- **Bulk Operations**: Select and approve/reject multiple entities
- **Confidence Filtering**: Filter entities by confidence thresholds
- **Real-time Editing**: Modify entity text, type, and confidence inline
- **New Entity Addition**: Add entities missed by automatic extraction

**User Actions:**
```python
# frontend/entity_editor.py
def display_entity_editor(self, entities: List[Dict], document_id: str):
    - Entity approval/rejection
    - Type modification
    - Confidence adjustment
    - New entity creation
    - Bulk selection operations
```

#### 2. Summary Editor (`SummaryEditor` class)
**Features:**
- **Interactive Text Editing**: Full-featured text editor for summary modification
- **AI Regeneration**: Option to regenerate summaries with AI assistance
- **Template Creation**: Quick summary templates for structured content
- **Version Control**: Track changes and maintain editing history
- **Approval Workflow**: Clear approval states and status tracking

**Editing Options:**
```python
# frontend/entity_editor.py
def display_summary_editor(self, summary: str, document_id: str):
    - Manual text editing
    - AI-powered regeneration
    - Template application
    - Reset to original
    - Export functionality
```

#### 3. Feedback Submission
**Process:**
```python
# frontend/entity_editor.py
def submit_feedback_to_backend(document_id: str, entity_results: Dict, summary_results: Dict):
    feedback_data = {
        "document_id": document_id,
        "entities": {
            "approved": [...],
            "rejected": [...],
            "edited": {...},
            "new": [...]
        },
        "summary": {
            "is_approved": True/False,
            "edited_content": "...",
            "approval_notes": "..."
        },
        "timestamp": "ISO format"
    }
```

### Backend Feedback Processing

#### API Endpoint
```python
# main.py
@app.post("/documents/{document_id}/feedback")
async def submit_feedback(document_id: str, feedback: FeedbackSubmission):
    - Validates feedback data
    - Updates document entities
    - Stores approval history
    - Triggers reprocessing if needed
```

#### Feedback Storage
```python
# Database models for feedback tracking
class FeedbackModel:
    - document_id: Reference to processed document
    - entity_feedback: JSON field with entity modifications
    - summary_feedback: JSON field with summary changes
    - user_id: Tracking user who provided feedback
    - timestamp: When feedback was submitted
    - status: approved/pending/rejected
```

---

## 🔄 Complete Workflow Integration

### End-to-End Processing Flow

```mermaid
graph TD
    A[Document Upload] --> B[Type Detection]
    B --> C[LangChain Parser Selection]
    C --> D[Content Extraction & Chunking]
    D --> E[AutoGen Workflow Orchestration]
    
    E --> F[Summarization Agent]
    E --> G[Entity Agent]
    E --> H[Validation Agent]
    
    F --> I[Summary Generation]
    G --> J[Entity Extraction]
    H --> K[Quality Validation]
    
    I --> L[Structured Output]
    J --> L
    K --> L
    
    L --> M[Human Review UI]
    M --> N[Entity Editor]
    M --> O[Summary Editor]
    
    N --> P[Entity Feedback]
    O --> Q[Summary Feedback]
    
    P --> R[Backend Submission]
    Q --> R
    
    R --> S[Feedback Storage]
    S --> T[Document Update]
    T --> U[Process Complete]
```

### Error Handling & Rollback

#### Automatic Rollback System
```python
# services/agents/workflow_orchestrator.py
if validation_result.get("rollback_decision", False):
    rollback_result = await self._execute_rollback(workflow_id, workflow_type, "Validation failed")
    result["rollback_executed"] = True
    result["rollback_result"] = rollback_result
```

#### Exception Recovery
- **Parser Failures**: Automatic fallback to alternative parsers
- **Agent Timeouts**: Retry mechanisms with exponential backoff  
- **Validation Failures**: Human intervention triggers and manual override options
- **UI Errors**: Session state recovery and progress preservation

### Performance Monitoring

#### Metrics Collection
```python
# services/metrics_storage.py
performance_metrics = {
    "execution_time": execution_time,
    "workflow_type": workflow_type,
    "document_id": str(document.id),
    "agent_results_count": len(result.get("agent_results", {})),
    "validation_passed": not result.get("validation", {}).get("rollback_decision", False)
}
```

#### Quality Tracking
- **Entity Extraction Accuracy**: Confidence scores and human approval rates
- **Summary Quality**: User satisfaction and editing frequency
- **Processing Performance**: Time metrics and resource utilization
- **Error Rates**: Failure frequency and recovery success rates

---

## 🚀 Getting Started with Milestone 2

### Quick Start Guide

1. **Start the Backend:**
   ```bash
   python run_api.py
   ```

2. **Launch the Frontend:**
   ```bash
   python start_feedback_ui.py
   ```

3. **Upload a Document:**
   - Navigate to the upload page
   - Select PDF, DOCX, HTML, or TXT file
   - Monitor processing status

4. **Review Results:**
   - Check the Feedback & Approval page
   - Review extracted entities and summaries
   - Make edits and approve content

5. **Submit Feedback:**
   - Complete your review
   - Submit feedback to improve the system
   - Export results if needed

### Configuration Options

```python
# Core configuration in core/config.py
CHUNK_SIZE = 1000          # Document chunking size
CHUNK_OVERLAP = 200        # Overlap between chunks
CONFIDENCE_THRESHOLD = 0.5  # Minimum entity confidence
MAX_CONTENT_LENGTH = 8000   # Max content for processing
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [FastAPI](https://fastapi.tiangolo.com/)
- [Streamlit](https://streamlit.io/)
- [LangChain](https://python.langchain.com/) for document parsing
- [AutoGen](https://microsoft.github.io/autogen/) for multi-agent workflows
- [LangSmith](https://www.langchain.com/langsmith) (optional)
