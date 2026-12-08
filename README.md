# Gioia-on-Steroids — Extensions & Roadmap

This repository contains **only our custom extensions** built on top of [`Samuli1337/gioia-on-steroids`](https://github.com/Samuli1337/gioia-on-steroids) (GOS), plus the full step-by-step usage guide in **[ROADMAP.md](ROADMAP.md)**.

## What Is Included

| Priority | Feature | File(s) |
|---|---|---|
| **1** | Multi-RQ side-by-side comparison (`qls multi`, `qls compare-runs`) | [`qls/multi.py`](qls/multi.py) |
| **2** | Paper Appendix B.5 scoring (`qls evaluate`) & Memory/Prior probes (`qls probe`) | [`qls/benchmark.py`](qls/benchmark.py), [`qls/probes.py`](qls/probes.py), [`examples/appendix_b5_template.yaml`](examples/appendix_b5_template.yaml) |
| **3** | Local pre-API anonymisation, `Me:`/`Doctor:` roles & Observation notes | [`qls/anonymize.py`](qls/anonymize.py) + [`patches/gos_wiring.patch`](patches/gos_wiring.patch) |
| **4** | Excel (`.xlsx`), Data Structure Figure (`.svg`/`.png`), REFI-QDA (`.qdpx` for MAXQDA), paper terms | [`qls/exports.py`](qls/exports.py), [`qls/labels.py`](qls/labels.py) |
| **5** | Faculty Web Review Screen (`qls serve RUN`) | [`qls/web.py`](qls/web.py) |
| **6** | Local OpenAI-compatible LLM runner (`--harness local`) | [`patches/gos_wiring.patch`](patches/gos_wiring.patch) |
| **Docs & Demo** | Usage roadmap, interactive web showcase & test suite | [`ROADMAP.md`](ROADMAP.md), [`scripts/demo_showcase.py`](scripts/demo_showcase.py), [`tests/test_extensions.py`](tests/test_extensions.py) |

---

## How to Apply & Run on Top of Base GOS

```bash
# 1. Clone base GOS
git clone https://github.com/Samuli1337/gioia-on-steroids.git
cd gioia-on-steroids

# 2. Copy these extension files into the base GOS folder and apply the CLI/wiring patch
cp -r ../gioia-on-steroids-extended/{qls,examples,scripts,tests,ROADMAP.md} .
git apply ../gioia-on-steroids-extended/patches/gos_wiring.patch

# 3. Install & verify
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest
```

For full commands and step-by-step workflows, see **[ROADMAP.md](ROADMAP.md)**.

---

## Live Web UI Screenshots (Proof)

### Overview Dashboard
![Overview Dashboard](screenshots/01_overview.png)

### 1. Multi-RQ Side-by-Side Comparison
![Multi-RQ Comparison](screenshots/02_multi_rq_comparison.png)

### 2. Paper Benchmark (Appendix B.5) & Memory Probes
![Paper Benchmark and Memory Probes](screenshots/03_paper_benchmark_probes.png)

### 3. Local ENT Anonymisation, Speaker Roles & Observation Notes
![Data Prep and Anonymiser](screenshots/04_data_prep_anonymiser.png)

### 4. Publication Data Structure Figure & Appendix Excel Preview
![Data Structure Figure and Excel](screenshots/05_figure_and_excel.png)

### 5. Faculty Web Review Screen (Buttons Instead of CLI)
![Faculty Web Review Screen](screenshots/06_web_review_buttons.png)
