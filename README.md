# LLM-Based Risk Analysis System (Prompt Engineering & Evaluation)

## Overview

This project explores how **large language models (LLMs)** can be integrated into a **risk assessment workflow** to analyse structured and unstructured data at scale.

Developed in collaboration with a Finnish SaaS company (Inclus AI), the goal was to improve how risk data, combining **quantitative scores and qualitative comments**, can be interpreted by LLMs to support decision-making.

---

## Problem

Risk assessments typically involve:

- numerical evaluations (e.g. likelihood, impact)  
- qualitative comments from multiple participants  

Manually analysing hundreds of such entries is:
- time-consuming  
- inconsistent  
- difficult to summarise  

LLMs offer a potential solution, but:

- struggle with **numerical + textual data together**  
- are prone to **hallucinations**  
- are not reliable for **analytical tasks without guidance**  

---

## Approach

We designed and evaluated multiple **prompt engineering strategies** to improve LLM performance on structured risk data.

### 1. Summary Generation
- Generate executive summaries from risk datasets  
- Constrain outputs to avoid hallucination  
- Force traceability by linking conclusions to source comments  

### 2. Quantitative → Qualitative Transformation
- Convert numerical scores into textual categories (e.g. “High”, “Medium”)  
- Improve LLM interpretation of mixed data types  
- Evaluate impact on ranking and summarisation accuracy  

### 3. Outlier Detection
- Use LLMs to re-evaluate comments numerically  
- Identify inconsistencies between comments and assigned scores  

### 4. Feature Extraction
- Extract structured signals from comments:
  - sentiment  
  - objectivity  
  - expertise  
  - argument strength  
- Use LLMs as a **semantic feature extractor**

---

## Evaluation

We assessed performance using both:

- **Quantitative validation**
  - correctness of top-risk identification  
  - comparison with ground truth rankings  

- **Qualitative validation**
  - consistency of summaries  
  - alignment with source data  

- **Hallucination analysis**
  - prompt constraints  
  - consistency-based evaluation (sampling methods)  
  - confidence estimation using token probabilities  

---

## Key Findings

- LLMs perform well on:
  - summarisation  
  - extracting insights from qualitative data  

- LLMs perform poorly on:
  - precise numerical reasoning  
  - counting and ranking tasks  

- Converting numerical values to text:
  - slightly improves performance  
  - reduces misinterpretation of data  

- Feature extraction is promising but:
  - highly dependent on **data quality**  
  - unreliable with short or vague inputs  

- Hallucination remains a major limitation:
  - cannot be fully eliminated  
  - must be controlled through prompt design and validation  

---

## Limitations

- Results depend heavily on:
  - prompt design  
  - data quality  

- LLM outputs are:
  - not fully reliable  
  - unsuitable for unsupervised decision-making  

- Dataset constraints:
  - limited size  
  - many low-information comments  

---

## Takeaways

This project demonstrates that LLMs can:

- support risk analysis workflows  
- reduce manual effort  
- provide structured insights from unstructured data  

However, they should be used as:

> **decision-support tools, not decision-makers**

---

## Notes

- Due to a non-disclosure agreement (NDA), the code and dataset associated with this project cannot be made publicly available.
- Full report available below  

📄 [Final Report (PDF)](./Inclus_AI_report.pdf)
