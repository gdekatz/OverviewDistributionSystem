# SI Project Architecture Diagrams



## System Overview

```mermaid
graph TB
    subgraph "SI Project Architecture"
        subgraph "Control Plane"
            SA[si_app<br/>Web Interface & API]
            DB[(SQLite Database)]
            SCHED[gocron<br/>Scheduler]
        end
        
        subgraph "Message Broker"
            OPQ[OPQ Broker<br/>Message Queue]
        end
        
        subgraph "Worker Fleet"
            W1[si_worker 1]
            W2[si_worker 2]
            W3[si_worker N...]
        end
        
        subgraph "Data Sources & Targets"
            subgraph "Data Sources"
                SQL[(SQL Databases<br/>Source Systems)]
            end
            
            subgraph "Data Targets"
                AZURE[Azure Storage<br/>Target Systems]
            end
        end
        
        subgraph "User Interface"
            WEB[Web Browser<br/>Dashboard & Management]
        end
    end
    
    %% Connections
    WEB --> SA
    SA --> DB
    SA --> SCHED
    SA --> OPQ
    SCHED --> OPQ
    OPQ --> W1
    OPQ --> W2
    OPQ --> W3
    W1 --> SQL
    W1 --> AZURE
    W2 --> SQL
    W2 --> AZURE
    W3 --> SQL
    W3 --> AZURE
    W1 --> SA
    W2 --> SA
    W3 --> SA
    
    %% Styling
    classDef control fill:#e1f5fe
    classDef broker fill:#f3e5f5
    classDef worker fill:#e8f5e8
    classDef source fill:#fff3e0
    classDef target fill:#e8f5e8
    classDef ui fill:#fce4ec
    
    class SA,DB,SCHED control
    class OPQ broker
    class W1,W2,W3 worker
    class SQL source
    class AZURE target
    class WEB ui
```

## Data Flow Pipeline

```mermaid
sequenceDiagram
    participant User
    participant SA as si_app
    participant DB as SQLite
    participant OPQ as OPQ Broker
    participant Worker as si_worker
    participant SQL as SQL DB
    participant Azure as Azure Storage
    
    %% Pipeline Creation
    User->>SA: Create Pipeline (Web UI)
    SA->>DB: Store Pipeline Config
    SA->>User: Success Response
    
    %% Manual Trigger
    User->>SA: Trigger Pipeline
    SA->>OPQ: Enqueue Job (manual)
    
    %% Scheduled Trigger
    Note over SA,SCHED: Scheduled Execution
    SCHED->>SA: Cron Trigger
    SA->>OPQ: Enqueue Job (scheduled)
    
    %% Worker Processing
    OPQ->>Worker: Assign Job
    Worker->>SA: Status: running
    SA->>User: WebSocket: Job Started
    
    Worker->>SQL: Execute Query / Read Table
    Worker->>Azure: Upload Data
    Worker->>SA: Status: success
    SA->>DB: Store History
    SA->>User: WebSocket: Job Complete
    
    %% Error Handling
    alt Job Fails
        Worker->>SA: Status: error
        SA->>DB: Store Error History
        SA->>User: WebSocket: Job Failed
    end
```

## Web Interface Architecture

```mermaid
graph LR
    subgraph "Web Application"
        subgraph "Pages"
            DASH[Dashboard<br/>/]
            PIPE[Pipelines<br/>/pipelines]
            CREATE[Create Pipeline<br/>/create_pipeline]
            EDIT[Edit Pipeline<br/>/edit_pipeline/:id]
            HIST[History<br/>/history]
        end
        
        subgraph "API Endpoints"
            REST[REST Operations<br/>Pipeline Management]
            WS[WebSocket<br/>Live Updates]
            STATUS[Status APIs<br/>Worker/Jobs]
        end
        
        subgraph "Backend Services"
            HAND[HTTP Handlers]
            SCHEDULER[gocron Engine]
            BROADCAST[WebSocket Hub]
        end
    end
    
    %% User Flow
    USER[User] --> DASH
    USER --> PIPE
    USER --> CREATE
    USER --> EDIT
    USER --> HIST
    
    %% Page Interactions
    DASH --> REST
    PIPE --> REST
    CREATE --> REST
    EDIT --> REST
    HIST --> REST
    
    %% Real-time Updates
    DASH --> WS
    PIPE --> WS
    
    %% Backend Connections
    REST --> HAND
    WS --> BROADCAST
    STATUS --> HAND
    HAND --> SCHEDULER
    BROADCAST --> STATUS
```

## Worker Processing Flow

```mermaid
flowchart TD
    START([Worker Start]) --> INIT[Load Configuration]
    INIT --> HEARTBEAT[Send Heartbeat to si_app]
    HEARTBEAT --> POLL[Poll OPQ for Jobs]
    
    POLL --> JOB{Job Available?}
    JOB -->|No| WAIT[Wait 5 seconds]
    WAIT --> HEARTBEAT
    
    JOB -->|Yes| FETCH[Fetch Job Details]
    FETCH --> STATUS_RUNNING[Send Status: running]
    STATUS_RUNNING --> TYPE{Pipeline Type}
    
    TYPE -->|Query| EXEC_QUERY[Execute SQL Query]
    TYPE -->|Table| READ_TABLE[Read Full Table]
    
    EXEC_QUERY --> PROCESS[Process Data in Chunks]
    READ_TABLE --> PROCESS
    
    PROCESS --> UPLOAD[Upload to Azure<br/>Flat or Hierarchical]
    UPLOAD --> STATUS_SUCCESS[Send Status: success]
    STATUS_SUCCESS --> HEARTBEAT
    
    %% Error Handling
    FETCH -->|Error| STATUS_ERROR[Send Status: error]
    EXEC_QUERY -->|Error| STATUS_ERROR
    READ_TABLE -->|Error| STATUS_ERROR
    PROCESS -->|Error| STATUS_ERROR
    UPLOAD -->|Error| STATUS_ERROR
    STATUS_ERROR --> HEARTBEAT
```

## SQL Operations & Data Collection

```mermaid
flowchart TD
    START([Data Collection Start]) --> MODE{Collection Mode}
    
    MODE -->|Full Load| FULL[Full Table Load<br/>SELECT * FROM table]
    MODE -->|Partial| PARTIAL[Partial Collection<br/>WHERE conditions]
    
    FULL --> CHUNK[Process in Chunks<br/>Configurable Size]
    PARTIAL --> CHUNK
    
    CHUNK --> TRANSFORM[Data Transformation<br/>Type Conversion & Validation]
    
    TRANSFORM --> UPSERT{Upsert Strategy}
    UPSERT -->|Insert New| INSERT[INSERT new records]
    UPSERT -->|Update Existing| UPDATE[UPDATE existing records]
    UPSERT -->|Skip Duplicates| SKIP[SKIP duplicate records]
    
    INSERT --> BATCH[Batch Processing]
    UPDATE --> BATCH
    SKIP --> BATCH
    
    BATCH --> READY[Data Ready for Azure Upload]
```

## Azure Storage Patterns

```mermaid
graph TB
    subgraph "Azure Storage Options"
        subgraph "Flat Storage"
            BLOB[Azure Blob Storage<br/>Flat Files<br/>CSV, JSON, Parquet]
            FILES[Single Files<br/>Large Datasets]
        end
        
        subgraph "Hierarchical Storage"
            DELTA[Delta Lake<br/>Partitioned Data<br/>Date/Type Based]
            FOLDERS[Folder Structure<br/>Hierarchical Organization]
        end
    end
    
    subgraph "Storage Patterns"
        subgraph "By Date"
            DAILY[Daily Folders<br/>/2024/01/15/]
            MONTHLY[Monthly Folders<br/>/2024/01/]
        end
        
        subgraph "By Type"
            TYPE_FOLDERS[Type-Based<br/>/customers/, /orders/]
            SCHEMA[Schema-Based<br/>/schema/table/]
        end
        
        subgraph "By Source"
            SOURCE_FOLDERS[Source System<br/>/erp/, /crm/]
            PIPELINE[Pipeline-Based<br/>/pipeline_id/]
        end
    end
    
    BLOB --> DAILY
    BLOB --> MONTHLY
    BLOB --> TYPE_FOLDERS
    BLOB --> SOURCE_FOLDERS
    
    DELTA --> DAILY
    DELTA --> MONTHLY
    DELTA --> TYPE_FOLDERS
    DELTA --> SOURCE_FOLDERS
    
    FILES --> DAILY
    FILES --> MONTHLY
    FILES --> TYPE_FOLDERS
    FILES --> SOURCE_FOLDERS
    
    FOLDERS --> DAILY
    FOLDERS --> MONTHLY
    FOLDERS --> TYPE_FOLDERS
    FOLDERS --> SOURCE_FOLDERS
```



## Message Flow with OPQ

```mermaid
graph TB
    subgraph "Message Flow"
        subgraph "Producers"
            SA[si_app<br/>Manual Triggers]
            SCHED[gocron<br/>Scheduled Triggers]
        end
        
        subgraph "Message Broker"
            OPQ[OPQ Broker]
            QUEUE[Job Queue]
            PERSIST[Persistent Storage]
        end
        
        subgraph "Consumers"
            W1[Worker 1]
            W2[Worker 2]
            W3[Worker N]
        end
    end
    
    %% Flow
    SA --> OPQ
    SCHED --> OPQ
    OPQ --> QUEUE
    QUEUE --> PERSIST
    QUEUE --> W1
    QUEUE --> W2
    QUEUE --> W3
    
    %% Acknowledgments
    W1 --> OPQ
    W2 --> OPQ
    W3 --> OPQ
```

## Error Handling & Recovery

```mermaid
stateDiagram-v2
    [*] --> Ready
    
    Ready --> Processing: Job Assigned
    Processing --> Running: Start Execution
    Running --> Success: Complete
    Running --> Error: Failure
    Error --> Ready: Retry/Recover
    Success --> Ready: Next Job
    
    Running --> Timeout: No Heartbeat
    Timeout --> Ready: Worker Restart
    
    %% Worker States
    Ready --> Connected: Register with si_app
    Connected --> Ready: Heartbeat Sent
    Connected --> Disconnected: Connection Lost
    Disconnected --> Connected: Reconnect
```

## Scalability Patterns

```mermaid
graph TB
    subgraph "Horizontal Scaling"
        subgraph "Load Balancing"
            LB[OPQ Broker<br/>Load Balancer]
        end
        
        subgraph "Worker Pool"
            W1[Worker 1]
            W2[Worker 2]
            W3[Worker 3]
            WN[Worker N]
        end
        
        subgraph "Data Sources"
            DB1[(Database 1)]
            DB2[(Database 2)]
            AZ1[Azure Container 1]
            AZ2[Azure Container 2]
        end
    end
    
    LB --> W1
    LB --> W2
    LB --> W3
    LB --> WN
    
    W1 --> DB1
    W1 --> AZ1
    W2 --> DB1
    W2 --> AZ2
    W3 --> DB2
    W3 --> AZ1
    WN --> DB2
    WN --> AZ2
```

## Configuration Management

```mermaid
graph LR
    subgraph "Configuration Layers"
        ENV[Environment Variables]
        JSON[Config Files]
        DB[Database Settings]
    end
    
    subgraph "Components"
        SA[si_app Config]
        OPQ[OPQ Config]
        WORKER[Worker Config]
    end
    
    ENV --> SA
    JSON --> SA
    JSON --> OPQ
    JSON --> WORKER
    DB --> SA
    
    subgraph "Config Types"
        AZURE[Azure Credentials]
        SQL[SQL Connection]
        SCHED[Cron Schedules]
        WORKER_SETTINGS[Worker Settings]
    end
    
    AZURE --> WORKER
    SQL --> SA
    SCHED --> SA
    WORKER_SETTINGS --> WORKER
```

## Monitoring & Observability

```mermaid
graph TB
    subgraph "Monitoring Stack"
        subgraph "Metrics Collection"
            HEART[Worker Heartbeats]
            STATUS[Job Status Updates]
            PERF[Performance Metrics]
        end
        
        subgraph "Real-time Updates"
            WS[WebSocket Hub]
            DASH[Live Dashboard]
        end
        
        subgraph "Historical Data"
            HIST_DB[(History Database)]
            LOGS[Execution Logs]
        end
    end
    
    HEART --> WS
    STATUS --> WS
    PERF --> WS
    
    WS --> DASH
    STATUS --> HIST_DB
    PERF --> LOGS
    
    subgraph "Alerting"
        ERRORS[Error Tracking]
        TIMEOUT[Timeout Detection]
    end
    
    ERRORS --> DASH
    TIMEOUT --> DASH
```

---

## Key Architectural Principles

1. **Microservices-Inspired**: Clear separation between control plane, message broker, and workers
2. **Event-Driven**: Asynchronous job processing via message queues
3. **Scalable**: Horizontal scaling through stateless workers
4. **Fault-Tolerant**: Persistent job storage and worker recovery
5. **Real-time**: WebSocket-based live updates
6. **Configurable**: Environment-based configuration management

## Component Interactions

- **si_app**: Central control plane for pipeline management
- **OPQ**: Reliable message broker for job distribution
- **si_workers**: Stateless job execution units
- **WebSocket**: Real-time status broadcasting
- **SQL**: Persistent storage for configurations and history
- **gocron**: Scheduled job execution

## Data Flow Patterns

- **SQL Operations**: Full load or partial collection with upsert strategies
- **Azure Storage**: Flat files or hierarchical 
- **Collection Modes**: 
  - Full table loads with chunked processing
  - Partial collections with WHERE conditions
  - Upsert operations (INSERT/UPDATE/SKIP duplicates)
- **Storage Organization**: Date-based, type-based, or source-based folder structures

This architecture ensures high availability, scalability, and maintainability for data integration workflows with flexible data collection and storage patterns.

---

## What is?

App is a centralised pipeline management platform that coordinates data copy operations between SQL databases and Azure targets. Think of it as the conductor of a distributed data orchestra, ensuring pipelines run reliably, scalably, and with full observability.

**Inspired by Azure Data Factory's limitations with Self-hosted Integration Runtime**, this application addresses the need for flexible data movement between on-premises SQL databases and cloud storage. While Data Factory's copy activity is constrained in self-hosted IR environments, si_app provides unlimited control over data extraction and transformation patterns.

The core concept follows modern data lake principles: **Source to RAW/Landing Zone**, with foundation for **RAW2SILVER** transformations in a Rust-based application. The Silver layer implements Delta Lake patterns where Rust's performance and memory safety provide superior capabilities for large-scale data transformations and delta operations.



**Why this stack?**
- **Go's concurrency model** perfectly matches distributed task coordination
- **SQLite's simplicity** enables easy deployment and backup
- **WebSocket integration** provides instant UI updates without polling
- **Custom message broker** gives us full control over reliability guarantees

## How It Handles Scale

The system is designed for **horizontal scalability**:

1. **Pipeline Scheduling**: Automated cron jobs enqueue tasks to OPQ
2. **Worker Pool**: Multiple worker instances compete for tasks via OPQ
3. **Load Balancing**: OPQ ensures fair task distribution
4. **Concurrency Control**: Configurable limits prevent resource exhaustion
5. **Fault Tolerance**: Workers can crash/restart without data loss

## Key Technical Challenges Solved

### **Real-time Status Updates**
Problem: How to show live pipeline progress without constant API polling?
Solution: WebSocket hub broadcasting status changes to all connected clients.

### **Distributed Coordination**
Problem: Coordinating multiple workers without single points of failure?
Solution: OPQ message broker with persistent queues and atomic operations.

### **Configuration Management**
Problem: Managing complex pipeline configurations across environments?
Solution: JSON and YAML config with sensible defaults and environment variable overrides.

## Monitoring & Observability

- **Live Dashboard**: Real-time pipeline status with worker counts
- **Execution History**: Detailed logs with duration and error tracking
- **Health Checks**: Worker heartbeat monitoring
- **Metrics Collection**: Performance data for optimization

## Impact & Results

- **Scalability**: Handles hundreds of concurrent pipelines. Not limited to the 1.5 ratio on SHIR (Concurrent pipelines run to VM cores)
- **Reliability**: Zero data loss through persistent queuing
- **Performance**: Sub-second response times for status updates
- **Maintainability**: Clean, modular codebase following Go good practices.(KISS)
