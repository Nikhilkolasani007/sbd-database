# SBD-Database

SBD (SatBinDee) is a unified database system that combines SQL, NoSQL (JSON), and vector embeddings into a single extensible engine with a shared query interface.

## Architecture Overview — SAT · BIN · DEE

SBD is built around three core data engines, each designed to handle a specific data model while sharing a unified execution and management layer.

### SAT — Structured Access & Transactions

- Relational / SQL-style data
- Tables, schemas, rows, and columns
- Deterministic queries and constraints
- Designed for structured data access and transactional operations

### BIN — Binary & Document Storage

- NoSQL-style storage
- JSON documents and key–value data
- Flexible or schema-less data modeling
- File-based persistence for simplicity and extensibility

### DEE — Distributed Embeddings Engine

- Vector database support
- Embeddings storage and similarity search
- Distance-based querying (e.g., cosine similarity, Euclidean distance)
- Designed for AI/ML-oriented data operations and semantic search use cases

## Naming Reference

SBD = SatBinDee  
S → Structured (SQL)  
B → Binary / Document (NoSQL)  
D → Data / Distributed Embeddings
