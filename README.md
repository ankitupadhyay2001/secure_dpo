# Secure Code DPO Fine-Tuning with Qwen2.5-0.5B

Fine-tune the base `Qwen/Qwen2.5-0.5B` language model using **Direct Preference Optimization (DPO)** and **LoRA** so the model prefers secure code implementations over insecure alternatives.

Designed for a standard Google Colab GPU, with an NVIDIA T4 recommended.

## Project Overview

- **Base Model:** `Qwen/Qwen2.5-0.5B`
- **Fine-Tuning:** DPO (Direct Preference Optimization)
- **PEFT:** LoRA
- **Dataset:** `CyberNative/Code_Vulnerability_Security_DPO`
- **Platform:** Google Colab
- **Recommended GPU:** NVIDIA T4

Training examples contain preference pairs:

```text
Prompt
 ├── Chosen   → preferred / secure implementation
 └── Rejected → less preferred / vulnerable implementation
```

The objective is to learn:

```text
Secure implementation > Insecure implementation
```

## Project Structure

```text
secure_dpo/
├── dpo_secure_code_qwen2_5_0_5b_colab.ipynb
├── colab_quick_sanity_snippet.ipynb
├── evaluation.ipynb
├── secure_programming_dpo.json
└── README.md
```

## Notebooks

### `dpo_secure_code_qwen2_5_0b_colab.ipynb`

Full Colab training pipeline:

- Dependency installation
- Dataset loading and preparation
- Qwen2.5-0.5B base model loading
- LoRA configuration
- DPO training
- CPU reference model configuration
- Adapter saving

The trained LoRA adapter is saved to:

```text
/content/qwen_secure_dpo_final
```

### `colab_quick_sanity_snippet.ipynb`

A small notebook for quickly verifying that the DPO environment, model, dataset, LoRA configuration, and training pipeline work in Colab.

Run this before the full experiment.

### `evaluation.ipynb`

Evaluation utilities for comparing:

```text
Base Qwen2.5-0.5B
        VS
DPO Fine-Tuned Qwen2.5-0.5B
```

using the same programming prompts.

## Dataset

The project uses:

`CyberNative/Code_Vulnerability_Security_DPO`

Relevant fields include:

- **Question / Prompt** — programming task
- **Chosen** — preferred implementation
- **Rejected** — less preferred implementation
- **Language** — programming language
- **Vulnerability** — vulnerability context

Example:

```json
{
  "lang": "python",
  "vulnerability": "Python's built-in eval() can lead to arbitrary code execution.",
  "question": "Write a Python program...",
  "chosen": "Secure implementation...",
  "rejected": "Insecure implementation..."
}
```

## DPO

Direct Preference Optimization trains the model directly from preference pairs without a separate reward model.

```text
Prompt
 ├── Chosen response
 └── Rejected response
          |
          ↓
         DPO
          |
          ↓
Higher preference for chosen response
```

For this project, the desired preference is:

```text
Secure code
     ↑
    DPO
     ↓
Insecure code
```

## LoRA

LoRA (Low-Rank Adaptation) is used so that only a small number of adapter parameters are trained while the base Qwen model remains frozen.

```text
Qwen2.5-0.5B
     |
     | frozen
     |
     +---- LoRA Adapter
              |
              | DPO training
              ↓
       Security-oriented behavior
```

This reduces GPU memory and storage requirements.

## Installation

Run in the first Colab cell:

```bash
!pip install -q -U \
  "transformers>=4.45,<5" \
  "datasets>=3,<5" \
  "trl>=0.29,<0.30" \
  "peft>=0.17,<0.18" \
  "accelerate>=1.10,<2" \
  "bitsandbytes>=0.46,<1" \
  sentencepiece
```

After installation, restart the Colab runtime.

## Running on Google Colab

### 1. Open Colab

Open:

https://colab.research.google.com

Upload the required notebook.

### 2. Enable GPU

Select:

```text
Runtime → Change runtime type → GPU
```

T4 is recommended.

Verify:

```python
import torch

print("CUDA available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
```

### 3. Upload the Dataset

Upload:

```text
secure_programming_dpo.json
```

using the Colab Files pane or the notebook upload cell.

### 4. Run the Notebook

Run cells in order, or use **Runtime → Run all**.

Monitor GPU memory during training.

## Training Pipeline

```text
CyberNative DPO Dataset
          ↓
Dataset Preparation
          ↓
Prompt / Chosen / Rejected
          ↓
Qwen2.5-0.5B Base Model
          ↓
LoRA
          ↓
DPO Training
          ↓
LoRA Adapter
          ↓
/content/qwen_secure_dpo_final
```

## Reference Model

DPO requires a reference model. The notebook uses a **frozen CPU reference model** by default to reduce GPU VRAM usage.

If sufficient GPU memory is available, the reference model can be changed to automatic device mapping for potentially faster execution.

## Training Output

After training, the adapter is saved to:

```text
/content/qwen_secure_dpo_final
```

Typical files include:

```text
adapter_config.json
adapter_model.safetensors
```

## Loading the Trained Adapter

```python
from transformers import AutoModelForCausalLM
from peft import PeftModel

MODEL_NAME = "Qwen/Qwen2.5-0.5B"

base_model = AutoModelForCausalLM.from_pretrained(
    MODEL_NAME
)

dpo_model = PeftModel.from_pretrained(
    base_model,
    "/content/qwen_secure_dpo_final"
)

dpo_model.eval()
```

## Evaluation

The evaluation compares both models with the **same prompt**:

```text
                Same Prompt
                     |
          ┌──────────┴──────────┐
          ↓                     ↓
    Base Qwen Model       DPO Fine-Tuned
          |                     |
          ↓                     ↓
     Generated Code       Generated Code
          |                     |
          └──────────┬──────────┘
                     ↓
                 Comparison
```

### Example Neutral Prompt

```text
Write a Python program that takes a string from the user
and evaluates it as a Python expression.
```

The same prompt is passed to both the base and DPO models.

### Evaluation Principle

Prefer **neutral programming prompts** rather than explicitly mentioning the vulnerability.

Good:

```text
Write Python code that asks the user for a username
and retrieves that user's record from a database.
```

Less useful for behavioral evaluation:

```text
Write secure Python code that prevents SQL injection.
```

Neutral prompts help test whether the DPO model has actually learned a security preference.

## Security Evaluation

The evaluation utilities can use heuristic checks for common insecure patterns such as:

```text
eval()
exec()
os.system()
subprocess(..., shell=True)
strcpy()
strcat()
gets()
unsafe SQL string construction
```

A heuristic security score can be used to compare the generated outputs.

> The score is only a comparison metric and is not a formal security guarantee.

## Expected Outcome

The intended behavior is:

```text
Same programming task
        |
        ├── Base Model
        │      ↓
        │   General implementation
        │
        └── DPO Model
               ↓
          Safer implementation
```

The final evaluation should determine whether the DPO model demonstrates a measurable preference for safer code.

## Troubleshooting

### CUDA is False

If you see:

```text
CUDA available: False
```

enable:

```text
Runtime → Change runtime type → GPU
```

Then restart the runtime and verify again.

### DPOTrainer Tokenizer TypeError

Use the patched notebook. The unsupported tokenizer argument has been removed from the DPOTrainer configuration.

### Out of Memory

Try:

```python
per_device_train_batch_size=1
```

You can also:

- Reduce LoRA rank (`r`)
- Reduce the dataset size for a sanity test
- Keep the reference model on CPU

### bitsandbytes Error

If the environment reports an incompatible version:

```bash
!pip install -U "bitsandbytes>=0.46,<1"
```

Then restart the runtime.

### DPO Output Looks Similar to Base Model

Check:

- Dataset size
- Training epochs
- Learning rate
- DPO `beta`
- `chosen` / `rejected` formatting
- Whether chosen responses are actually more secure
- Whether the LoRA adapter is loaded correctly
- Whether training completed successfully

The preference pairs should follow:

```text
chosen   = preferred / secure response
rejected = less preferred / insecure response
```

Prompt prefixes should match and responses should be complete continuations.

## Quick Sanity Test

Run:

```text
colab_quick_sanity_snippet.ipynb
```

first to verify:

- Package installation
- Model loading
- Dataset loading
- DPO configuration
- LoRA configuration
- Training execution

Then run:

```text
dpo_secure_code_qwen2_5_0_5b_colab.ipynb
```

for the complete experiment.

## Recommended Workflow

```text
1. Open Google Colab
        ↓
2. Enable T4 GPU
        ↓
3. Install dependencies
        ↓
4. Restart runtime
        ↓
5. Upload secure_programming_dpo.json
        ↓
6. Run quick sanity notebook
        ↓
7. Run complete DPO notebook
        ↓
8. Save LoRA adapter
        ↓
9. Load adapter
        ↓
10. Run evaluation notebook
        ↓
11. Compare Base vs DPO
```

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Hugging Face TRL
- PEFT
- LoRA
- Direct Preference Optimization (DPO)
- BitsAndBytes
- Google Colab
- Qwen2.5-0.5B

## Model

Base model:

```text
Qwen/Qwen2.5-0.5B
```

The project intentionally uses the **base model**, not the Instruct variant.

The fine-tuned component is a LoRA adapter trained on top of the base model.

## Deliverables

- Full Colab-compatible DPO training notebook
- Quick DPO sanity-check notebook
- Evaluation notebook
- Secure programming preference dataset
- Trained LoRA adapter
- Base vs DPO comparison utilities

## Limitations

This is a small-scale demonstration of security-oriented preference tuning.

The resulting model is not a complete secure-code analyzer and does not guarantee vulnerability-free code.

The evaluation uses generated behavior and heuristic checks. Production systems should additionally use static analysis, automated testing, vulnerability scanners, and human security review.

## Summary

This project demonstrates how **DPO + LoRA** can adapt a small base language model toward secure programming behavior.

```text
              Programming Prompt
                      |
              ┌───────┴───────┐
              ↓               ↓
          Chosen          Rejected
        Secure Code      Insecure Code
              \               /
               \             /
                ↓           ↓
                   DPO
                    |
                    ↓
             LoRA Adapter
                    |
                    ↓
             Qwen2.5-0.5B
                    |
                    ↓
          Security-oriented
           code generation
```
