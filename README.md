**Project Overview**
- **Goal:** Fine-tune a base Qwen model (`Qwen/Qwen2.5-0.5B`) with DPO+LoRA so the model prefers secure code implementations over insecure ones. This workspace contains the training notebook, a short Colab sanity script, and evaluation utilities.

**Files of interest**
- [dpo_secure_code_qwen2_5_0_5b_colab.ipynb](dpo_secure_code_qwen2_5_0_5b_colab.ipynb#L1): Full Colab notebook (patched to load a frozen CPU reference model for DPO).
- [colab_quick_sanity_snippet.ipynb](colab_quick_sanity_snippet.ipynb#L1): Tiny, ready-to-run Colab notebook for a fast DPO sanity check (use this first).
- [evaluation.ipynb](evaluation.ipynb#L1): Evaluation notebook with base vs DPO comparison helpers.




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



**Open the notebooks in Google Colab**

There are two simple ways to open the notebooks in Colab:

- Upload manually:
  1. Go to https://colab.research.google.com
  2. Select the "Upload" tab and upload one of these files from the `secure_dpo` folder: `dpo_secure_code_qwen2_5_0_5b_colab.ipynb`, `colab_quick_sanity_snippet.ipynb`, or `evaluation.ipynb`.

- Open directly from GitHub (after you push this repo):
  - Use the Colab GitHub URL pattern replacing `<user>` and `<repo>`:
    `https://colab.research.google.com/github/<user>/<repo>/blob/main/secure_dpo/dpo_secure_code_qwen2_5_0_5b_colab.ipynb`

**Run the notebook**
1. In Colab select Runtime → Change runtime type → GPU (T4 recommended) and press Save.
2. Run the first cell (install dependencies). When it finishes, Runtime → Restart runtime (recommended).
3. Upload `secure_programming_dpo.json` using the left Files pane (or use the upload cell inside the notebook).
4. Run cells in order (Runtime → Run all or step through manually). Monitor the output and GPU memory.

**Notes**
- The notebooks were created to be Colab-friendly; the DPO reference model is loaded on CPU by default to reduce VRAM usage. If you have ample GPU RAM you may change the reference `device_map` to `"auto"` for slightly faster generation.
- For a quick verification use `colab_quick_sanity_snippet.ipynb` first, then run the full `dpo_secure_code_qwen2_5_0_5b_colab.ipynb` for a longer experiment.

**Saving & Packaging**
- After training, the notebook saves the LoRA adapter to `/content/qwen_secure_dpo_final` 



**Troubleshooting**
- TypeError about `tokenizer` in `DPOTrainer`: ensure you are using the patched notebook — the unsupported kwarg was removed.
- OOM errors: keep `ref_model` on CPU (already set), reduce `per_device_train_batch_size`, reduce LoRA rank (`r`), or use smaller sample sizes for testing.
- If trained outputs remain unchanged: increase `num_train_epochs`, increase dataset size used for training, or adjust `learning_rate`/`beta`. Validate dataset pairs (prompt prefixes must match; chosen and rejected should be complete continuations).
