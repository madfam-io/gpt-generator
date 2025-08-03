# GPT Generator Software Specification v1.0

## Executive Summary

The GPT Generator is a web application that creates role-specific AI assistant prompts by mapping organizational positions to Mexican government competency standards (RENEC) and occupation classifications (SINCO). The system will initially serve internal company needs, with planned expansion to consultants, HR professionals, and executives managing 1-100 organizational roles.

### Key Capabilities
- Automated competency mapping using AI-driven suggestions
- Custom GPT prompt generation for each organizational role
- Integration with digital tools (MCP, API, agentic browser, CLI)
- Periodic synchronization with government data sources
- Manual override and customization options

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          Frontend (Next.js)                      │
├─────────────────────────────────────────────────────────────────┤
│                      API Gateway (Kong/AWS)                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │   Auth     │  │   Core     │  │   Data     │  │    AI     │ │
│  │  Service   │  │   API      │  │   Sync     │  │  Service  │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │
│  │PostgreSQL  │  │   Redis    │  │Elasticsearch│ │ S3/Minio  │ │
│  │(Primary DB)│  │  (Cache)   │  │  (Search)   │ │ (Storage) │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Microservices Design

1. **Authentication Service**: JWT-based auth, role management, API key generation
2. **Core API Service**: Organization management, role definitions, mapping operations
3. **Data Sync Service**: Government API integration, update detection, data transformation
4. **AI Service**: Competency suggestions, prompt generation, NLP processing

## Data Architecture

### Database Schema

```sql
-- Core Tables
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    industry_sinco_code VARCHAR(10),
    size_category VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    hierarchy_level INTEGER,
    department VARCHAR(255),
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Government Data Tables
CREATE TABLE renec_competencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ec_code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    sector_code VARCHAR(10),
    functional_area VARCHAR(255),
    version VARCHAR(10),
    publication_date DATE,
    raw_data JSONB,
    last_synced TIMESTAMP,
    checksum VARCHAR(64)
);

CREATE TABLE sinco_occupations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sinco_code VARCHAR(10) UNIQUE NOT NULL,
    division INTEGER,
    main_group INTEGER,
    subgroup INTEGER,
    unit_group INTEGER,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    competency_level INTEGER,
    raw_data JSONB,
    last_synced TIMESTAMP,
    checksum VARCHAR(64)
);

-- Mapping Tables
CREATE TABLE role_competency_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id UUID REFERENCES roles(id),
    competency_id UUID REFERENCES renec_competencies(id),
    proficiency_level INTEGER CHECK (proficiency_level BETWEEN 1 AND 5),
    importance_weight DECIMAL(3,2) CHECK (importance_weight BETWEEN 0 AND 1),
    mapping_source VARCHAR(50), -- 'ai_suggested', 'manual', 'template'
    confidence_score DECIMAL(3,2),
    approved_by UUID,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE role_occupation_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id UUID REFERENCES roles(id),
    occupation_id UUID REFERENCES sinco_occupations(id),
    match_percentage DECIMAL(5,2),
    mapping_source VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- GPT Prompts
CREATE TABLE gpt_prompts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id UUID REFERENCES roles(id),
    version INTEGER DEFAULT 1,
    system_prompt TEXT NOT NULL,
    role_context TEXT,
    competency_instructions JSONB,
    tool_access JSONB,
    behavioral_guidelines TEXT,
    success_metrics TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sync Management
CREATE TABLE sync_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source VARCHAR(50), -- 'renec', 'sinco'
    sync_type VARCHAR(50), -- 'full', 'incremental'
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    records_processed INTEGER,
    records_added INTEGER,
    records_updated INTEGER,
    errors JSONB,
    status VARCHAR(50)
);

-- Indexes for Performance
CREATE INDEX idx_renec_sector ON renec_competencies(sector_code);
CREATE INDEX idx_renec_search ON renec_competencies USING GIN(to_tsvector('spanish', title || ' ' || description));
CREATE INDEX idx_sinco_hierarchy ON sinco_occupations(division, main_group, subgroup, unit_group);
CREATE INDEX idx_role_mappings ON role_competency_mappings(role_id, importance_weight DESC);
CREATE INDEX idx_sync_status ON sync_logs(source, status, completed_at DESC);
```

### Data Synchronization Strategy

#### Initial Data Load
```python
class InitialDataLoader:
    def __init__(self):
        self.renec_api = "https://datos.gob.mx/api/3/action/"
        self.inegi_api = "https://www.inegi.org.mx/app/api/indicadores/"
        
    async def load_renec_data(self):
        """
        1. Fetch complete RENEC dataset via CKAN API
        2. Process in batches of 100 records
        3. Calculate checksums for change detection
        4. Store raw JSON alongside normalized data
        """
        
    async def load_sinco_data(self):
        """
        1. Authenticate with INEGI token
        2. Download hierarchical classification data
        3. Build parent-child relationships
        4. Store with version tracking
        """
```

#### Incremental Updates
```python
class DataSyncService:
    def __init__(self):
        self.sync_interval = timedelta(days=7)  # Weekly by default
        
    async def check_for_updates(self):
        """
        1. Query government APIs for last modified dates
        2. Compare checksums with stored data
        3. Fetch only changed records
        4. Update local database with version history
        5. Trigger re-mapping for affected roles
        """
        
    async def handle_update_conflicts(self):
        """
        1. Preserve manual overrides
        2. Flag deprecated competencies
        3. Notify users of significant changes
        4. Maintain audit trail
        """
```

## Core Features

### 1. Organization & Role Management

```typescript
interface Organization {
  id: string;
  name: string;
  industrySincoCode?: string;
  roles: Role[];
  templates: RoleTemplate[];
}

interface Role {
  id: string;
  title: string;
  description: string;
  hierarchyLevel: number;
  department: string;
  competencyMappings: CompetencyMapping[];
  occupationMappings: OccupationMapping[];
  currentPrompt?: GPTPrompt;
}
```

### 2. Intelligent Mapping Engine

```python
class MappingEngine:
    def __init__(self):
        self.embeddings_model = "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
        
    async def suggest_competencies(self, role: Role) -> List[CompetencySuggestion]:
        """
        1. Generate embeddings for role description
        2. Search similar competencies using vector similarity
        3. Apply industry and hierarchy filters
        4. Rank by relevance score
        5. Return top 10 suggestions with confidence scores
        """
        
    async def map_to_sinco(self, role: Role) -> List[OccupationMatch]:
        """
        1. Extract key terms from role title/description
        2. Match against SINCO hierarchy
        3. Consider competency level alignment
        4. Return matches with similarity percentages
        """
```

### 3. GPT Prompt Generation

```python
class PromptGenerator:
    def generate_role_prompt(self, role: Role, mappings: List[CompetencyMapping]) -> GPTPrompt:
        """
        Generates comprehensive system prompt including:
        - Role identity and context
        - Competency-based instructions
        - Tool access permissions
        - Behavioral guidelines
        - Success metrics
        """
        
        prompt_template = """
        # Role: {role_title}
        
        ## Identity
        You are a {role_title} in a {industry} organization. {role_description}
        
        ## Core Competencies
        Your role requires expertise in the following areas:
        {competency_list}
        
        ## Specific Standards
        You must demonstrate proficiency according to these standards:
        {detailed_competencies}
        
        ## Tool Access
        You have access to the following tools:
        {tool_permissions}
        
        ## Success Metrics
        Your performance is measured by:
        {success_indicators}
        
        ## Behavioral Guidelines
        {professional_conduct}
        """
        
        return self.populate_template(prompt_template, role, mappings)
```

### 4. Manual Override Interface

```typescript
interface ManualOverride {
  roleId: string;
  competencyId: string;
  action: 'add' | 'remove' | 'modify';
  justification: string;
  overriddenBy: string;
  timestamp: Date;
}
```

## API Design

### RESTful Endpoints

```yaml
# Authentication
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout

# Organizations
GET    /api/organizations
POST   /api/organizations
GET    /api/organizations/{id}
PUT    /api/organizations/{id}
DELETE /api/organizations/{id}

# Roles
GET    /api/organizations/{orgId}/roles
POST   /api/organizations/{orgId}/roles
GET    /api/roles/{id}
PUT    /api/roles/{id}
DELETE /api/roles/{id}

# Competency Mapping
GET    /api/roles/{id}/competencies/suggestions
POST   /api/roles/{id}/competencies
PUT    /api/roles/{id}/competencies/{mappingId}
DELETE /api/roles/{id}/competencies/{mappingId}

# Prompt Generation
GET    /api/roles/{id}/prompts/current
POST   /api/roles/{id}/prompts/generate
GET    /api/roles/{id}/prompts/history
POST   /api/roles/{id}/prompts/{promptId}/activate

# Data Management
GET    /api/data/competencies/search?q={query}
GET    /api/data/occupations/search?q={query}
GET    /api/data/sync/status
POST   /api/data/sync/trigger

# Batch Operations
POST   /api/batch/roles/import
POST   /api/batch/mappings/generate
GET    /api/batch/jobs/{jobId}/status

# Export
GET    /api/export/organization/{id}/prompts
GET    /api/export/role/{id}/specification
```

### GraphQL Alternative

```graphql
type Query {
  organization(id: ID!): Organization
  role(id: ID!): Role
  searchCompetencies(query: String!, limit: Int): [Competency!]!
  searchOccupations(query: String!, limit: Int): [Occupation!]!
}

type Mutation {
  createRole(input: CreateRoleInput!): Role!
  mapCompetency(roleId: ID!, competencyId: ID!, proficiency: Int!): CompetencyMapping!
  generatePrompt(roleId: ID!): GPTPrompt!
  approveMapping(mappingId: ID!): CompetencyMapping!
}

type Subscription {
  syncProgress(source: DataSource!): SyncStatus!
  mappingUpdates(roleId: ID!): MappingUpdate!
}
```

## Technology Stack

### Backend
- **Runtime**: Node.js 20 LTS with TypeScript
- **Framework**: NestJS (modular architecture)
- **API**: GraphQL (Apollo Server) + REST (Express)
- **Database**: PostgreSQL 15 + pgvector extension
- **Cache**: Redis 7
- **Search**: Elasticsearch 8
- **Queue**: Bull (Redis-based)
- **ORM**: Prisma (type-safe database access)

### Frontend
- **Framework**: Next.js 14 (App Router)
- **UI Library**: shadcn/ui + Tailwind CSS
- **State Management**: Zustand + React Query
- **Forms**: React Hook Form + Zod
- **Charts**: Recharts
- **Tables**: TanStack Table

### AI/ML Services
- **Embeddings**: Sentence Transformers via Hugging Face
- **Vector Search**: pgvector or Pinecone
- **LLM Integration**: OpenAI API / Anthropic Claude
- **NLP**: spaCy (Spanish language model)

### Infrastructure
- **Container**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack
- **APM**: Sentry

## Security Considerations

### Authentication & Authorization
```typescript
enum Permission {
  // Organization level
  ORG_VIEW = 'org:view',
  ORG_EDIT = 'org:edit',
  ORG_DELETE = 'org:delete',
  
  // Role management
  ROLE_CREATE = 'role:create',
  ROLE_EDIT = 'role:edit',
  ROLE_DELETE = 'role:delete',
  
  // Mapping operations
  MAPPING_VIEW = 'mapping:view',
  MAPPING_SUGGEST = 'mapping:suggest',
  MAPPING_OVERRIDE = 'mapping:override',
  
  // Prompt generation
  PROMPT_GENERATE = 'prompt:generate',
  PROMPT_EDIT = 'prompt:edit',
  PROMPT_EXPORT = 'prompt:export',
  
  // System administration
  SYNC_TRIGGER = 'sync:trigger',
  SYNC_CONFIGURE = 'sync:configure'
}
```

### Data Protection
- Encryption at rest (AES-256)
- TLS 1.3 for all API communications
- Row-level security for multi-tenant data
- Audit logging for all data modifications
- GDPR compliance for personal data

## Performance Requirements

### Response Times
- API endpoint response: < 200ms (p95)
- Search operations: < 500ms (p95)
- Prompt generation: < 3s (p95)
- Bulk import (100 roles): < 30s

### Scalability Targets
- Concurrent users: 1,000
- Organizations: 10,000
- Roles per organization: 100
- Total competency mappings: 1M
- API requests/second: 1,000

### Optimization Strategies
1. **Database**: Connection pooling, read replicas, partitioning
2. **Caching**: Redis for session data, computed prompts, API responses
3. **Search**: Elasticsearch for full-text competency search
4. **CDN**: Static asset delivery
5. **Queue**: Async processing for heavy operations

## Implementation Phases

### Phase 1: Foundation (Weeks 1-4)
- [ ] Setup development environment
- [ ] Implement authentication service
- [ ] Create database schema
- [ ] Build initial data loader for RENEC/SINCO
- [ ] Develop basic CRUD APIs

### Phase 2: Core Features (Weeks 5-8)
- [ ] Implement organization/role management
- [ ] Build competency search functionality
- [ ] Create mapping suggestion engine
- [ ] Develop manual override interface
- [ ] Add data synchronization service

### Phase 3: AI Integration (Weeks 9-11)
- [ ] Implement embeddings generation
- [ ] Build similarity search
- [ ] Create prompt generation engine
- [ ] Add confidence scoring
- [ ] Develop prompt customization

### Phase 4: Advanced Features (Weeks 12-14)
- [ ] Implement batch operations
- [ ] Add role templates
- [ ] Build export functionality
- [ ] Create analytics dashboard
- [ ] Develop webhook notifications

### Phase 5: Production Readiness (Weeks 15-16)
- [ ] Performance optimization
- [ ] Security audit
- [ ] Load testing
- [ ] Documentation
- [ ] Deployment automation

## Monitoring & Maintenance

### Key Metrics
```yaml
# Application metrics
- API response times
- Error rates by endpoint
- Active users/sessions
- Database query performance

# Business metrics
- Roles created per day
- Mappings generated vs manual
- Prompt generation success rate
- Sync job completion times

# Infrastructure metrics
- CPU/Memory usage
- Database connections
- Cache hit rates
- Queue depth
```

### Alerting Rules
- API error rate > 1%
- Response time > 1s (p99)
- Sync job failure
- Database connection pool exhaustion
- Disk usage > 80%

## Testing Strategy

### Unit Tests
- Service layer business logic
- Mapping algorithms
- Prompt generation templates
- Data transformation functions

### Integration Tests
- API endpoint contracts
- Database operations
- External API integrations
- Authentication flows

### E2E Tests
- Complete user workflows
- Role creation to prompt export
- Sync job execution
- Batch import operations

### Performance Tests
- Load testing with k6
- Database query optimization
- Caching effectiveness
- Concurrent user scenarios

## Documentation Requirements

### Technical Documentation
- API reference (OpenAPI/Swagger)
- Database schema diagrams
- Architecture decision records
- Deployment guides

### User Documentation
- Admin user guide
- Mapping best practices
- Prompt customization guide
- Troubleshooting manual

### Developer Documentation
- Local setup instructions
- Contributing guidelines
- Code style guide
- PR review checklist

## Future Enhancements

### Version 2.0 Features
- Multi-language support (English translations)
- Mobile application
- Advanced analytics and insights
- Integration with HR systems
- Competency gap analysis
- Training recommendation engine

### Integration Opportunities
- HRIS platforms (Workday, SAP SuccessFactors)
- Learning Management Systems
- Performance review tools
- Recruitment platforms
- Microsoft Teams / Slack bots

## Success Criteria

### Technical Success
- 99.9% uptime
- < 200ms average API response
- Zero data loss during sync
- Successful scaling to 100 concurrent users

### Business Success
- 80% of mappings accepted without override
- 90% user satisfaction with generated prompts
- 50% reduction in role setup time
- Successful deployment for all company roles

## Risk Mitigation

### Technical Risks
1. **Government API changes**: Version detection, fallback mechanisms
2. **Data quality issues**: Validation rules, manual review queues
3. **Performance degradation**: Monitoring, auto-scaling, caching
4. **Security breaches**: Regular audits, penetration testing

### Business Risks
1. **Low adoption**: User training, change management
2. **Inaccurate mappings**: Human review process, feedback loops
3. **Compliance issues**: Legal review, data governance
4. **Scope creep**: Strict phase gates, MVP focus

## Appendices

### A. Government API Reference
- RENEC CKAN API documentation
- INEGI authentication guide
- Rate limiting considerations
- Error handling patterns

### B. Competency Mapping Algorithm
- Embedding generation process
- Similarity calculation methods
- Weighting factors
- Confidence score computation

### C. Prompt Template Library
- Base templates by role type
- Industry-specific modifications
- Tool permission matrices
- Success metric examples

### D. Database Migration Strategy
- Version control for schema
- Rollback procedures
- Data integrity checks
- Performance impact analysis
