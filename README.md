# TADA: Translate, Adapt and Draft Text
### CAS Applied Data Science – Final Project
**University of Bern**

---

## Author

**Viktor Suter** — Co-author of the TADA project.
This repository serves as submission for the CAS Applied Data Science final project.

The project was developed in collaboration with David Schwelien.

---

## Full Project Repository

The complete project (including all code, notebooks, documentation, and the full written report) is available in the shared project repository:

**[https://github.com/Tao-Pi/CAS-Applied-Data-Science/tree/main/AA%20-%20Final%20Project%20and%20Report](https://github.com/Tao-Pi/CAS-Applied-Data-Science/tree/main/AA%20-%20Final%20Project%20and%20Report)**

---

## Project Summary

**TADA** is a production-oriented AI system designed to automate multilingual content workflows for **SWI swissinfo.ch**.

It automates the full pipeline from article ingestion to draft publication:

- Ingests publication events from the SRG Publication Data Platform via **Kafka**
- Translates and adapts articles into multiple target languages using LLMs
- Applies language-specific editorial and stylistic rules
- Automatically creates draft articles in WordPress Multisite** via REST API
- Enables human editorial verification before final publication

### Key characteristics
- Production-focused, built on existing enterprise infrastructure
- Designed to scale across 10+ languages
- Capable of handling up to ~1,300 articles/day
- Bridges data engineering, AI, and editorial workflows

---

## Technologies

- Azure Databricks
- Apache Kafka (SRG PDP)
- Large Language Models
- WordPress REST API
- Python

---

*CAS Applied Data Science, University of Bern. Final Project Submission by Viktor Suter*
