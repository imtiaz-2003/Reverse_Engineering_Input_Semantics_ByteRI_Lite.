# ByteRI-Lite: Input Structure and Semantic Inference System

## 🔍 Overview
**ByteRI-Lite** is a simplified research-inspired system for reverse engineering program inputs. It infers both input structure and semantic relationships from observed executions and generates valid synthetic inputs based on the learned model.

This project is inspired by research systems such as **ByteRI** (Binary Input Reverse Engineering), which aim to automatically reconstruct input grammars from program behavior.

## 🎯 Objectives
* **Infer input structure** (header + fields + arrays)
* **Discover simple semantic relationships** between fields
* **Generate valid synthetic inputs**
* **Evaluate consistency** of learned models
* **Visualize input distributions** and model behavior

## 🧠 Core Idea
Given a set of observed inputs, the system:
1. **Partitions** inputs into structured components.
2. **Hypothesizes** a semantic rule (e.g., COUNT, SUM).
3. **Validates** the rule across samples.
4. **Uses the rule** to generate new valid inputs.

> **Cycle:** Infer → Validate → Generate → Evaluate

## ⚙️ System Pipeline
### 1. Structure Inference
Extracts header and value fields. Assumes format: `header, v1, v2, v3, ...`

### 2. Semantic Inference
Tests candidate relations:
* **COUNT**: Header = number of values
* **SUM**: Header = sum of values
* **MAX / MIN / MEAN**: (Optional extensions)

### 3. Input Generation & Evaluation
Generates new inputs that satisfy the inferred rule and measures the accuracy and consistency of the semantic model.

### 4. Visualization
Generates histograms of value distributions, input sizes, and model stability summaries.

## 📊 Example Output
```text
Semantic Relation: COUNT
Accuracy: 100.00%
Samples Tested: 50
Status: Strong model (high consistency)
```

## 🧪 Technologies Used
* **Python**
* **Google Colab**
* **NumPy**
* **Matplotlib**

## 📌 Limitations
* Supports only simple semantic relations (COUNT, SUM, etc.)
* No deep control-flow or binary analysis (yet)
* Assumes clean structured input format
* Does not yet handle real binaries or taint analysis

## 🚀 Future Work
* Integrate dynamic taint analysis simulation
* Support nested structures (arrays of records)
* Extend semantic rules (offset, checksum, product relations)
* Apply to real binary input traces

## 🎓 Academic Value
This project demonstrates basic principles of input grammar inference and semantic modeling, serving as a foundation for fuzzing and program analysis research.

## 👨‍💻 Author
**Muhammad Imtiaz**  
BSIT Student — GCUF Pakistan  
*Interest: Program Analysis, Security, Reverse Engineering*

## 📎 How to Run
1. Open `ByteRI_Lite_Input_Grammar_Inference.ipynb` in **Google Colab**.
2. Run all cells sequentially.
3. Observe inferred model, generated inputs, and evaluation results.

## ⭐ Acknowledgment
Inspired by research in binary input reverse engineering systems such as **ByteRI** and grammar inference frameworks used in security analysis and fuzzing.
