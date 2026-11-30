# ResearchGuard AI

**An Evidence-Grounded Multi-Agent AI System for Academic Research and Hallucination Mitigation**

## Overview

ResearchGuard AI is an AI-powered research assistant being developed to improve the reliability of AI-generated academic summaries.

Large Language Models (LLMs) can produce inaccurate, misleading, or unsupported information, commonly referred to as hallucinations.

ResearchGuard AI aims to address this problem by verifying generated claims against evidence from original research papers, identifying potential factual errors, and attempting evidence-based corrections. Claims without sufficient supporting evidence will be flagged for further review.

## Project Goals

The project aims to:

1. **Research Paper Processing:** Extract and process academic papers from PDF files and arXiv.
2. **Retrieval-Augmented Generation (RAG):** Retrieve relevant passages from research papers to support AI-generated responses.
3. **Multi-Agent AI System:** Develop specialised agents for summarisation, fact-checking, and correction.
4. **Hallucination Detection:** Identify incorrect, misleading, and unsupported claims using source evidence.
5. **Evidence-Based Correction:** Attempt to correct factual errors while flagging claims that cannot be reliably verified.
6. **Performance Evaluation:** Measure factual reliability, inference latency, token usage, and computational cost.
7. **Application Development:** Build an interactive interface and API for research paper analysis.
8. **Testing and Deployment:** Implement automated tests, CI/CD, containerisation, and cloud deployment.

## Planned Tech Stack

- **Programming Language:** Python
- **LLM Frameworks:** LangChain, LangGraph
- **Large Language Models:** OpenAI and Google Gemini
- **Retrieval:** FAISS, embeddings, RAG
- **Document Processing:** PyMuPDF, arXiv API
- **Backend:** FastAPI, Pydantic
- **Frontend:** Streamlit
- **Testing:** pytest
- **DevOps:** Git, GitHub Actions, Docker

## Development Status

**Status: Work in Progress**

This repository is a from-scratch rebuild and engineering extension of an MSc research project focused on agentic AI and hallucination mitigation in academic literature reviews.

Features will be implemented, tested, and documented incrementally using professional Git and GitHub workflows.

## Development Approach

The project follows an iterative development process involving:

- Feature branches and pull requests
- Meaningful Git commits
- Modular Python development
- Automated testing
- Reproducible experiments
- Technical documentation
- Continuous integration and deployment

## Future Documentation

As development progresses, this README will include:

- System architecture
- Installation and setup instructions
- API documentation
- Experimental results and limitations
- Application screenshots
- Live deployment link

## Project Background

Developed as an independent AI engineering portfolio project building on research undertaken during the MSc Data Science and Analytics programme at the University of Hertfordshire.