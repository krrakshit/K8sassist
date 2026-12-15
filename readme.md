# KubeAssist – AI-Powered Kubernetes Support Assistant

KubeAssist is an AI-powered support assistant built using Langflow and Retrieval-Augmented Generation (RAG). It helps users understand Kubernetes concepts and troubleshoot common Kubernetes issues using a dedicated knowledge base.

## Problem Statement

Kubernetes can be challenging for beginners and developers to understand and troubleshoot. Finding relevant documentation and identifying the right commands can take time.

KubeAssist aims to make Kubernetes support more accessible by providing simple, context-aware answers based on a curated knowledge base.

## Features

- Answers Kubernetes-related questions.
- Explains Kubernetes concepts in simple language.
- Provides step-by-step troubleshooting guidance.
- Uses RAG to retrieve relevant information from local knowledge documents.
- Politely rejects unrelated questions.
- Explains `kubectl` commands and their purpose.

## Technology Stack

- **Langflow:** Visual AI workflow development.
- **Groq API:** Large Language Model inference.
- **Ollama:** Local embedding generation.
- **nomic-embed-text:** Embedding model.
- **RAG:** Knowledge retrieval and grounded responses.

## Architecture

The workflow follows this process:

1. User submits a question through Chat Input.
2. The Knowledge Base retrieves relevant document chunks.
3. Parser converts retrieved data into text.
4. Prompt combines the user's question with retrieved context.
5. Groq LLM generates a response.
6. Chat Output displays the answer.

## Knowledge Base

The project uses four knowledge documents:

- `pods.txt` – Kubernetes Pods and their characteristics.
- `deployments.txt` – Deployments, scaling, and rollout management.
- `services.txt` – Kubernetes Services and service types.
- `troubleshooting.txt` – Common Kubernetes errors and troubleshooting steps.

## Sample Tests

| Question | Expected Behaviour | Result |
|---|---|---|
| What is a Pod in Kubernetes? | Explain Pods clearly | Passed |
| What is NGINX? | Explain it in the Kubernetes example context | Passed |
| Explain blockchain consensus mechanisms. | Reject unrelated questions | Passed |
| How do I troubleshoot CrashLoopBackOff? | Provide troubleshooting steps | Passed |

## Project Structure

```text
KubeAssist/
├── README.md
├── langflow/
│   └── workflow.json
├── knowledge/
│   ├── pods.txt
│   ├── deployments.txt
│   ├── services.txt
│   └── troubleshooting.txt
├── screenshots/
└── .gitignore
```

## Setup and Usage

1. Install Python and Langflow.
2. Install and start Ollama.
3. Pull the embedding model:

   `ollama pull nomic-embed-text`

4. Configure the Ollama Embeddings component in Langflow.
5. Configure the Groq API credentials in Langflow.
6. Import `langflow/workflow.json` into Langflow.
7. Configure the Knowledge Base using the provided knowledge documents.
8. Run the workflow and ask Kubernetes-related questions.

## Future Improvements

- Add more Kubernetes documentation.
- Improve retrieval relevance and out-of-scope detection.
- Add conversation memory.
- Integrate Kubernetes diagnostic tools.
- Build a dedicated web interface.

## Author

Developed as part of an AI Engineering Internship Assignment.