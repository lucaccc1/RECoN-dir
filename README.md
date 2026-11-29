# 🔍 RECoN/dir

An end-to-end automated pipeline for evaluating Large Language Models on **reverse engineering and semantic recovery of stripped C binaries**. The framework compiles C source algorithms into paired debug/stripped binaries, extracts Hex-Rays pseudo-C decompilations via headless IDA Pro, enriches call-site context through first-level semantic inlining, runs local LLM inference via Ollama, and benchmarks predicted function/variable names using both lexical metrics and an **LLM-as-a-Judge** semantic evaluator.

> *Developed as my Bachelor's Thesis in Computer Engineering at **Sapienza University of Rome**.*

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![IDA Pro](https://img.shields.io/badge/Disassembler-IDA%20Pro%20%2F%20Hex--Rays-00599C)

## Architecture & Pipeline

### 1. Compilation & Headless IDA Pro Extraction (`scripts/build_dataset.sh`, `scripts/ida/`)
* **Paired Binary Compilation:** Compiles a multi-domain C algorithm dataset (sorting, graphs, dynamic programming, cryptography, networking, data structures, numerical methods) into unstripped (`dataset/bin_debug/`) and stripped (`dataset/bin_stripped/`) binaries.
* **Ground-Truth Extraction (`extract_gt.py`):** Runs IDA Pro in batch/headless mode (`ida_auto.auto_wait()`) on debug binaries, filtering out compiler/runtime stubs (`_init`, `frame_dummy`, `FUNC_LIB`, `FUNC_THUNK`, `sub_*`) to map each function address (`0x...`) to its original symbol name and local variables (`lvars`).
* **Decompiled Code Extraction (`extract_decomp.py`):** Decompiles stripped binaries via the Hex-Rays API, extracting stripped identifiers (`sub_*`), pseudo-C code, and placeholder local variables into structured JSON inputs (`data/llm_inputs/`).
* **First-Level Semantic Inlining (`inliner.py`):** Expands caller context by inlining callee implementations (`data/llm_inputs_inlined/`) to measure how additional inter-procedural context affects LLM reasoning accuracy and latency.

### 2. Local LLM Inference & Structured Reverse Engineering (`scripts/ai_engine/client.py`)
* Evaluates open-weight code models locally via **Ollama**-including `qwen2.5-coder:14b`, `deepseek-coder-v2:16b`, and `starcoder2:15b`-across both standard and inlined datasets.
* Uses a structured reverse-engineering prompt guiding the model through syscall/library identification, data-flow analysis, control-flow inspection, and domain inference before enforcing strict JSON output (`suggested_function_name` in `snake_case` and `suggested_variables`).
* Tracks function complexity tiers (`SMALL` $\le 10$ LOC, `MEDIUM` $\le 50$ LOC, `LARGE` $> 50$ LOC) and per-function inference time (`execution_time`).

### 3. Multi-Dimensional Evaluation & LaTeX Reporting (`scripts/evaluation/main.py`)
Because semantically valid function names often differ lexically from ground truth (e.g., `compute_gcd` vs. `euclid_greatest_common_divisor`), every prediction is scored across **five complementary metrics**:

| Metric | Type | Implementation Details |
| :--- | :---: | :--- |
| **Exact Match** | Lexical (Strict) | Binary match (`1` / `0`) against original debug symbol |
| **Levenshtein Similarity** | Lexical (Edit) | `thefuzz.fuzz.ratio` computed on raw and `_`-normalized names |
| **Jaccard Index** | Token Overlap | Splits `camelCase` and `snake_case` tokens to measure keyword coverage |
| **Cosine Similarity** | Subword N-Gram | Character `(2, 3)`-gram `CountVectorizer` cosine similarity |
| **LLM-as-a-Judge** | Semantic | Deterministic (`temperature=0.0`) evaluation via `gemini-3-flash-preview` verifying whether the predicted name faithfully describes the ground-truth C logic |

Running `scripts/evaluation/main.py` aggregates all JSON evaluation reports into 300-DPI **Seaborn/Matplotlib** plots (`data/graphs/`)-covering global comparisons, domain categories, LOC size impact, inlining gains, inter-model disagreement/agreement matrices, and accuracy-vs-latency tradeoffs-alongside publication-ready **LaTeX tables**.

## Project Structure

```text
├── data/
│   ├── ground_truth/             # Original symbol names & lvars extracted from debug binaries
│   ├── llm_inputs/               # Stripped Hex-Rays pseudo-C JSON inputs
│   ├── llm_inputs_inlined/       # Context-enriched JSON inputs via 1st-level semantic inlining
│   ├── evaluation_reports/       # Per-binary, per-model JSON evaluation logs & metrics
│   └── graphs/                   # Generated 300-DPI charts and LaTeX tables
├── dataset/
│   ├── src/                      # C source files across 20+ algorithmic & system domains
│   ├── bin_debug/                # Compiled binaries with debug symbols
│   └── bin_stripped/             # Stripped target binaries for decompilation
├── scripts/
│   ├── build_dataset.sh          # Compiles C sources into paired debug/stripped binaries
│   ├── run_ida.sh                # Headless IDA Pro batch runner for GT & stripped extraction
│   ├── ida/
│   │   ├── extract_gt.py         # IDAPython ground-truth extractor
│   │   ├── extract_decomp.py     # IDAPython Hex-Rays pseudo-C extractor
│   │   └── inliner.py            # First-level semantic call-graph inliner
│   ├── ai_engine/
│   │   └── client.py             # Ollama inference runner + lexical & LLM-as-a-Judge scorer
│   ├── evaluation/
│   │   ├── main.py               # Master script for charts and LaTeX table generation
│   │   ├── data_loader.py        # Report aggregator and dataframe builder
│   │   └── *.py                  # Specialized plotters (global, category, size, inlining, tradeoff, disagreement)
│   └── fix/
│       └── fix_dimension.py      # Dataset metadata repair utility
├── requirements.txt
└── README.md
```

## Prerequisites & Installation

1. **System Tools:**
   * **IDA Pro** with the **Hex-Rays Decompiler** plugin (`idat64` accessible in `PATH` or configured in `scripts/run_ida.sh`).
   * **Ollama** installed and running locally, with target models pulled:
     ```bash
     ollama pull <model_name>
     ```

2. **Python Environment:**
   ```bash
   git clone [https://github.com/lucaccc1/valutazione-llm-per-analisi-statica-binari.git](https://github.com/lucaccc1/valutazione-llm-per-analisi-statica-binari.git)
   cd valutazione-llm-per-analisi-statica-binari
   pip install -r requirements.txt
   ```

3. **Environment Variables:**
   Create a `.env` file in the project root containing your Gemini API key for the LLM-as-a-Judge module:
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

## Quickstart

### 1. Build Binaries, Extract Decompilations & Apply Inlining
```bash
./scripts/build_dataset.sh && ./scripts/run_ida.sh && python scripts/ida/inliner.py
```

### 2. Run LLM Inference & Semantic Evaluation
Configure the target model (`modello`) and input dataset (`llm_inputs` vs. `llm_inputs_inlined`) in `scripts/ai_engine/client.py`, then run:
```bash
python scripts/ai_engine/client.py
```

### 3. Generate Graphs & LaTeX Tables
```bash
python scripts/evaluation/main.py
```
