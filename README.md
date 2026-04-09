# C2E - Claim to Evidence

Fact-checking system for health and scientific claims.

## Installation

```bash
pip install -r requirements.txt
```

## Quick Start

```python
from dataloader.load_datasets import load_scifact, load_healthver, load_pubhealth

# Load datasets
scifact = load_scifact()
healthver = load_healthver()
pubhealth = load_pubhealth()
```

## Structure

- `dataloader/` - Dataset loaders for SCIFACT, HEALTHVER, PUBHEALTH
- `helpers/` - LLM and PubMed utilities
- `methods/` - Fact-checking methods (RAG, few-shot, FLARE)
- `experiments/` - Usage examples and experiments
