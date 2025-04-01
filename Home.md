### Objectives

Testing an experimental approach to customized user directed practical education by using AI assisted tools.

Can you understand the contents of a research paper by asking AI agents to implement concepts described in the paper?


### Goal: Learn Golang, CockroachDB Internals, and Distributed Database Design


In this project, I will upload the CockroachDB paper pdf and ask Cursor (auto selecting the agent) to build a working implementation of the concepts described in the paper.

I have zero experience with Golang and minimal professional experience with systems programming.


### Limitations:

When I have used cursor to build projects with technologies that I do have professional experience with, I find that it (auto selected agent) often picks approaches that might be outdated or uses workflows that are deprecated (ie create-react-app) with dependency conflicts. 
This can be resolved with further prompting but I am assuming that there may be similar blindspots here.

### Prompt for initialization:


<img width="371" alt="image" src="https://github.com/user-attachments/assets/3915808f-aac4-4b14-a37b-2615afabf6dd" />

<img width="1110" alt="image" src="https://github.com/user-attachments/assets/06da6bd7-480c-4712-83b5-df78462ecaf5" />

<img width="1110" alt="image" src="https://github.com/user-attachments/assets/a2349b3c-e54c-476a-8eb6-004c495c306b" />

<img width="1110" alt="image" src="https://github.com/user-attachments/assets/066c0a2a-9f66-41f6-8446-d6ab0712cbc5" />

<img width="1110" alt="image" src="https://github.com/user-attachments/assets/80f80d0f-9cff-451f-b44c-d65f9fd49523" />

<img width="1110" alt="image" src="https://github.com/user-attachments/assets/3e77c598-11b3-4682-a93c-291ccc4fcd91" />

```
I've implemented a basic distributed transactional database based on the CockroachDB paper. Here's a summary of the components:
Storage Layer (internal/storage/):
engine.go: Defines the storage engine interface
mvcc.go: Implements Multi-Version Concurrency Control
memory.go: A simple in-memory storage engine implementation
Transaction Layer (internal/transaction/):
transaction.go: Implements distributed transaction management with two-phase commit
Distribution Layer (internal/distribution/):
node.go: Implements node membership and Raft consensus protocol
SQL Layer (internal/sql/):
parser.go: Basic SQL parser for handling simple SQL operations
executor.go: SQL execution engine
Server (cmd/server/):
main.go: HTTP server that ties everything together
```




