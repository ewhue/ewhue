# Hi, I'm Qingbin Yang (`ewhue`) 👋

**Data Science & Intelligent Systems** · Undergraduate in *Data Science and Big Data Technology* @ **Anhui University (安徽大学 · 数据科学与大数据技术)**

Focusing on the intersection of **Scientific Computing**, **Control Systems Simulation**, and **Industrial AI Engineering** — bridging numerical optimization & dynamic system modeling with reliable, verifiable LLM/Agent software.

---

## Core Focus Areas · 核心研究与工程方向

- **Scientific Computing & Tensor Linear Systems · 科学计算与张量线性求解**
  - Independent verification, reproducible RGB image deblurring benchmarks, noisy semi-convergence studies, and `rfft` operator profiling for **Adaptive Momentum Residual Tensor Kaczmarz (`AmRTK`)** under the `t-product` (*grounded in Zuo et al., Applied Mathematics Letters 187, 2027, 110208*).
- **Dynamic System Modeling & Control Simulation · 动态系统建模与控制仿真**
  - Pure-Python classical & modern control simulation (`NumPy` / `SciPy`): discrete PID with filtered derivative-on-measurement and anti-windup, sampling/processing delay Bode phase-margin erosion, inverted-pendulum linearization with Kalman/PBH rank verification, discrete `LQR + Kalman Filter` state estimation, lead-lag noise trade-offs, and Smith predictor dead-time compensation.
- **Industrial RAG & Tool-Calling Agent Engineering · 工业级 RAG 与智能体工程**
  - Production-oriented `FastAPI` + `LangChain` + `FAISS` / `ChromaDB` architectures, `BM25 + Dense RRF` hybrid retrieval with offline retrieval evaluation, end-to-end SSE streaming with disconnect guards, `contextvars`-isolated multi-user ReAct tool execution, and `pytest`-verified pipelines.

---

## Featured Repositories · 代表项目矩阵

| Repository | Domain & Stack | Verified Highlights |
| :--- | :--- | :--- |
| **[tproduct-amrtk-deblur](https://github.com/ewhue/tproduct-amrtk-deblur)** | `Python` · `NumPy` · `SciPy` · `t-Product` | Independent verification of Lemma 1 / Thm 1 (`<1e-12`), `TBEM/RTK/RTK-HB/AmRTK` random & RGB deblurring benchmarks, noisy semi-convergence early-stopping, and cached `rfft` operator profiling |
| **[control-systems-sim-lab](https://github.com/ewhue/control-systems-sim-lab)** | `Python` · `SciPy` · `PID` · `LQR + Kalman` | 3-module pure-Python control lab covering Anti-Windup PID & delay phase-margin collapse, nonlinear cart-pole `LQR + Kalman` state estimation, lead-lag HF noise analysis & Smith predictor |
| **[rag-knowledge-copilot](https://github.com/ewhue/rag-knowledge-copilot)** | `FastAPI` · `MySQL` · `FAISS` · `BM25` · `Streamlit` | End-to-end SSE streaming (`TTFT`), `BM25 + Dense RRF` hybrid retrieval benchmark, DB–vector rollback compensation, atomic BM25 persistence, and 23 offline `pytest` checks |
| **[rag-react-agent](https://github.com/ewhue/rag-react-agent)** | `LangChain` · `ChromaDB` · `contextvars` · `Streamlit` | `ContextVar`-isolated concurrent ReAct tool execution, negation-safe intent routing, `@monitor_tool` trace observability sidebar, motor stall/thermal safety rules, and 16 offline `pytest` checks |

---

## Tech Stack · 技术栈

- **Languages & Scientific Computing**: `Python`, `NumPy`, `SciPy`, `Matplotlib`, `scikit-image`, `MATLAB`
- **AI / LLM / ML**: `Scikit-learn`, `LangChain`, `FAISS`, `ChromaDB`, `jieba`
- **Backend & Engineering**: `FastAPI`, `SQLAlchemy`, `MySQL`, `Docker`, `Streamlit`, `pytest`, `Git`
