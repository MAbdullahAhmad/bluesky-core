# BlueSky Multi-Agent Orchestration Platform - Developer Summary

## Overview

BlueSky is a fully serverless, horizontally scalable multi-agent system built on AWS. It processes unstructured content at enterprise scale, orchestrating millions of AI agents concurrently. The platform is multi-tenant with strict data isolation—every data piece (files, vectors, graph nodes, memory entries, workflows) carries a tenant identifier.

## Core Architecture Principles

- **Serverless**: All components use AWS Lambda, Step Functions, and managed services for elastic scaling
- **Event-driven**: Agents communicate via HTTP (API Gateway) or async messages (SQS/EventBridge)
- **Multi-tenant**: Tenant-scoped data isolation enforced at storage and index levels
- **Modular**: Loosely coupled services that scale independently

## Key Components

### 1. Ingestion & Enrichment Pipeline

Event-driven pipeline of specialized agents processing raw content into structured, searchable data.

#### Pipeline Agents
- **IngestorAgent**
  - Entry point for file uploads (API or S3 ObjectCreated events)
  - Tags objects with `tenant_id` and user tags
  - Stores raw files in tenant's S3 bucket
  - Emits events to trigger downstream processing

- **ParserAgent**
  - Extracts text and metadata from files
  - Uses type-specific libraries: PDFPlumber (PDFs), python-docx (Word), FFmpeg + Whisper (audio/video), BeautifulSoup (HTML)
  - Writes extracted text to S3 and updates DynamoDB metadata

- **ChunkerAgent**
  - Implements "small-to-big" chunking strategy
  - Divides by natural boundaries (slides, paragraphs, sections)
  - Merges smaller chunks to fit token limits (~500 tokens per chunk)
  - Outputs chunks with positional metadata

- **EmbedderAgent**
  - Transforms text chunks into vector embeddings
  - Uses LLM embedding APIs (Amazon Bedrock Titan, OpenAI text-embedding-ada)
  - Writes vectors to tenant's vector store (OpenSearch with k-NN plugin)
  - Stores metadata: document ID, chunk ID, source type, classification labels, RBAC tags
  - Operates asynchronously or in parallel for throughput

- **GraphBuilderAgent**
  - Extracts entities and relationships from text
  - Uses LLM + NLP libraries (spaCy) to identify entities and relations
  - Writes triples (subject, predicate, object) to Amazon Neptune
  - Links graph nodes/edges back to source documents
  - Labels graph with `tenant_id` and access role

- **Classifier Agent**
  - LLM-powered classification of business context
  - Produces structured JSON (`ClassifierResult`) with:
    - `classification`: High-level category (Finance, HR, Legal, etc.)
    - `subtype`/`JTBD`: Specific job type (Process Invoice, Submit Expense, etc.)
    - `summary`: Short document summary
    - `entities`: Extracted entities (people, orgs, amounts)
    - `assigned_role`: RBAC role for access control
    - `retention_policy`: Suggested data retention class
    - `folder_path`: Proposed storage path
  - Provides confidence score; routes to human review if below threshold

- **Workflow Router**
  - Takes classifier output and decides if automated workflow should trigger
  - Looks up JTBD intent in workflow registry
  - Invokes Orchestrator to start matching workflow
  - Creates "gap" tickets for undefined workflows

#### Pipeline Flow
1. Upload/Intake → IngestorAgent stores file, raises event
2. Parse → ParserAgent converts to text
3. Chunk → ChunkerAgent splits text
4. Classify → Classifier produces metadata
5. Embed & Enrich → EmbedderAgent indexes vectors; GraphBuilderAgent builds graph
6. Store & Organize → File moved/tagged based on classification, metadata saved
7. Workflow Dispatch → Workflow Router triggers orchestrator if needed

### 2. Knowledge Retrieval Engine

Hybrid retrieval combining three query modalities for rich context.

#### Retrieval Methods
- **Vector Semantic Search**
  - Encodes query into embedding vector
  - Queries vector index (OpenSearch k-NN) for top-k similar chunks
  - Returns chunks with metadata (document ID, section, assigned_role)
  - Supports metadata filtering (role, date range)
  - Real-time performance (tens of milliseconds) via approximated nearest neighbor algorithms

- **Graph-based Retrieval**
  - Queries Neptune knowledge graph for entities and relationships
  - Uses SPARQL or Gremlin queries
  - Scoped by tenant
  - Powerful for relational questions (who manages X, what deals involve Y)

- **Metadata and Keyword Search**
  - Traditional filtered keyword search via DynamoDB/OpenSearch
  - Filter by classification, exact ID, or name lookups

#### RetrievalAgent Service
- Compiles results from all sources
- Returns context package: top-ranked text chunks (with citations) + graph facts + metadata
- Agents call multiple retrieval APIs: semantic memory, graph memory, short-term memory

### 3. Memory Architecture

Explicit memory subsystem providing various scopes and durations of memory.

#### Memory Types
- **Short-Term Memory**
  - Transient store for recent interactions/session context
  - Stored in Redis with TTL or size limit
  - Holds latest N items or last M minutes

- **Working Memory**
  - Scratchpad for ongoing task
  - Stores intermediate results, key facts for current workflow
  - Keyed by workflow/task ID in Redis
  - Cleared when task completes

- **Semantic Memory**
  - Long-term store of important facts and summaries
  - Agents periodically summarize episodic memories into semantic memory
  - Stored as vector embeddings or text in knowledge store
  - Indexed in OpenSearch for relevance retrieval

- **Episodic Memory**
  - Detailed log of past experiences/interactions
  - Full dialogue history or action logs
  - Stored append-only (S3 logs or database table)
  - Pruned/summarized over time per retention policy

- **Procedural Memory**
  - Store for know-how and step-by-step procedures
  - Maps to tools and workflows agents can use
  - Stored in DynamoDB (static, structured data)

- **Persona Memory**
  - Agent identity, role, and style information
  - Defines tone, constraints, domain-specific knowledge
  - Stored in DynamoDB or config store
  - Loaded to shape agent's system prompt

- **Workflow (Task) Memory**
  - Context/state for multi-step workflows
  - Shared context object in DynamoDB or Step Functions input/output
  - Tracks progress, outputs from each step, data for later steps

#### Memory Service API
- Provides CRUD operations for each memory type
- Abstracts underlying stores (Redis, S3, DynamoDB, etc.)
- Unified interface: `MemoryService.add("short_term", conversation_id, message)`
- Supports multi-agent collaboration via shared memory spaces

#### Best Practices
- Continuous summarization: episodic → semantic memory
- Trim older short-term memory to manage scale
- Prevents memory overload while preserving important information

### 4. Workflow Orchestration

Serverless orchestration using AWS Step Functions and n8n integration for multi-step JTBD workflows.

#### JTBD Workflow Library
- Library of Jobs-To-Be-Done templates across departments
- Each JTBD entry defines:
  - Name & Description
  - Business Function (department)
  - Intent Type (CreateRecord, GenerateReport, DraftResponse, etc.)
  - Trigger Sources (email, Slack, web form)
  - Required Subflows (modular steps)
  - Existing Workflow status
- Stored as structured JSON and human-readable MD
- Used by Classifier and Orchestrator for workflow routing

#### Workflow Registry
- Stored in DynamoDB, keyed by JTBD or ID
- Each workflow entry includes:
  - `provider`: stepfn (Step Functions), n8n, or http (external service)
  - `workflow_id`/`arn`: State machine ARN or n8n workflow ID
  - Input/Output Schema: JSON schemas for validation
  - Version & Status: version number, active/inactive

#### AWS Step Functions Orchestrator
- Central `OrchestratorStateMachine` manages complex agent workflows
- Features:
  - Map state with parallel branches for independent tasks
  - Dependency resolution via task tokens and join parallel branches
  - Each step invokes Lambda (agent) or publishes to SQS Agent Task Queue
  - Context passing (initial data, intermediate results, tenant_id, correlation ID)
  - Error handling: retries with backoff, catch handlers, circuit breakers
  - Safe deployment gates: staging, shadow traffic, canary rollouts, versioned workflows

#### AgentManager
- Manages agent execution
- Implemented as Lambda triggers on SQS
- Each agent type has its own queue and consumer

#### n8n Workflow Integration
- Platform can call external n8n workflows
- Workflow registry supports `provider = 'n8n'` entries
- n8n Connector Service (Lambda) uses n8n REST API to start workflows
- Agents wait for response via polling or webhooks

#### Dynamic Workflow Creation
- **WorkflowBuilderAgent** (Workflow Factory) can create new n8n workflows on-the-fly
- Process:
  1. Plans workflow by decomposing JTBD into sub-tasks
  2. Uses code-generation model to generate n8n workflow JSON
  3. Validates and tests workflow
  4. Registers in workflow registry
- Enables runtime extensibility without redeployment

### 5. Dynamic Agent & Tool Registry

Runtime extensibility for agents and tools without platform redeployment.

#### Agent Template Registry
- Stores agent definitions: prompts, skills, allowed tools
- Enables on-the-fly creation of new agents from templates
- Agent types can be instantiated dynamically

#### Tool Catalog
- Stores metadata for APIs/services agents can call
- New tools can be added at runtime
- Agents discover and use tools from catalog

### 6. Evaluation & Learning Loop

Continuous improvement mechanism for agent performance optimization.

#### Evaluation Service
- Monitors success rates, latency, errors, user feedback
- Tracks metrics per workflow
- Captures performance signals

#### RL Trainer Agent
- Uses evaluation signals for reinforcement learning
- Fine-tunes prompts, updates confidence thresholds
- Suggests policy changes
- Safe A/B testing before production rollout

### 7. Security & Governance

Enterprise-grade security woven through every component.

#### Multi-Tenant Data Isolation
- Strict enforcement: each tenant's data partitioned in storage and indices
- Every document, task, and data piece labeled with tenant_id
- Storage systems scoped per tenant

#### Role-Based Access Control (RBAC)
- Governs which agents/users can access data
- Documents and tasks labeled with assigned role (e.g., FinanceTeam)
- Classifier assigns roles during classification

#### IAM & Authentication
- Each agent runs with least-privilege IAM role
- All interactions authenticated/authorized (zero-trust approach)
- IAM roles scoped to minimal required permissions

#### Audit & Compliance
- Comprehensive audit logging of all interactions
- Encryption of data in transit and at rest
- Compliance measures: SOC 2, HIPAA, GDPR
- Audit logs stored for compliance retention periods

### 8. Monitoring & Observability

Comprehensive observability for system health and performance.

#### Logging
- Structured logs with correlation IDs
- CloudWatch Logs for all Lambda functions
- Log aggregation and search

#### Metrics
- CloudWatch Metrics for:
  - Agent execution times
  - Workflow success/failure rates
  - Queue depths
  - API latency
  - Error rates
- Custom business metrics (documents processed, workflows completed)

#### Distributed Tracing
- AWS X-Ray for request tracing across services
- Tracks flow through ingestion pipeline, orchestration, agent calls

#### Alerting
- CloudWatch Alarms for:
  - High error rates
  - Latency spikes
  - Queue buildup
  - Memory limits
  - Security alerts (unauthorized access, secret access violations)
- Integration with SNS, Slack, OpsGenie

#### Audit Dashboard
- Compliance tracking: GDPR deletion requests, encryption key rotation, audit log integrity

### 9. Configuration & Schema Management

#### Configuration Management
- Non-secret config values (confidence thresholds, feature flags) in DynamoDB or AWS AppConfig
- Environment-specific configurations
- Version-controlled configs
- Can be updated by RL Trainer without code changes

#### Schema Evolution
- Versioned JSON structures between agents
- Process:
  1. Update schema file (e.g., `classifier_result_schema.json`)
  2. Update producer agent (optionally at first)
  3. Update consumers to handle both versions
  4. Roll out with backward compatibility
  5. Use schema validation in dev/test
- Schema versioning ensures predictable integrations

### 10. Developer Workflow Example

Adding a new JTBD automation (e.g., "Process Job Application Emails" for HR):

1. Define JTBD in library (`expanded_jtbd.json`) with triggers and subflows
2. Implement new agent logic or tools (e.g., resume parsing agent)
3. Write code and tests
4. Deploy via CI/CD
5. Run WorkflowBuilderAgent in dev to generate workflow (or code manually)
6. Review and approve workflow
7. Add workflow to registry (Step Functions ASL or n8n flow)
8. Test end-to-end in staging
9. Enable in production (flip `existing_workflow` to true with workflow ID)
10. Monitor logs and metrics for real cases

## Technical Implementation Details

### Storage Systems
- **S3**: Raw files, extracted text, logs
- **DynamoDB**: Metadata, document records, memory entries, workflow registry, configs
- **OpenSearch**: Vector embeddings (k-NN plugin), semantic search
- **Neptune**: Knowledge graph (entities and relationships)
- **Redis**: Short-term and working memory (fast cache)

### Communication Patterns
- **Synchronous**: HTTP via API Gateway for request/response
- **Asynchronous**: SQS/EventBridge for event-driven processing
- **Agent Queues**: SQS queues per agent type for task distribution

### Scalability Features
- **Serverless**: Auto-scaling Lambda functions
- **Parallel Processing**: Independent tasks run concurrently
- **Queue-based**: SQS for decoupling and load distribution
- **Tenant Isolation**: Separate queues/throughput per tenant if needed

### Error Handling
- **Retries**: Exponential backoff for transient failures
- **Circuit Breakers**: Prevent infinite retry loops
- **Human-in-the-Loop**: Routes uncertain classifications for review
- **Safe Deployment**: Canary rollouts, shadow traffic, versioned workflows

## Key Design Principles

- **Modularity and Composability**: Agents and workflows as reusable building blocks
- **Schema and Contract Adherence**: Consistent interfaces (e.g., classifier JSON format)
- **Least Privilege**: Minimal access, role-based tagging, permission verification
- **Continuous Improvement**: Evaluation loop and human feedback for automation confidence
- **Transparency and Observability**: Comprehensive logging and dashboards
- **User-Centric Design**: Human-in-the-loop for safety and collaboration

## JTBD Library Examples

The platform supports extensive Jobs-To-Be-Done across departments:

- **Customer Support**: Convert email to ticket, intelligent reply, escalation alerts, report generation
- **Sales**: CRM lead creation, draft sales replies, auto-schedule demos, generate quotes
- **Marketing**: Social media posts, campaign creation, content distribution
- **Finance**: Process invoices, capture expenses, generate reports, approval workflows
- **HR**: Job applicant processing, interview scheduling, offer generation, policy questions
- **IT/Operations**: Helpdesk tickets, access requests, system alerts, incident management
- **Legal**: Case logging, contract drafting, compliance queries, e-discovery
- **Product**: Feature requests, feedback logging, release notes, demo scheduling
- **Security**: Security alerts, phishing analysis, compliance data deletion

Each JTBD maps to workflows with defined subflows, triggers, and integrations.

