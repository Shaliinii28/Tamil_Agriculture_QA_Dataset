# Tamil Agriculture QA Dataset (2020–2025)

## Overview

This repository contains a curated Tamil Question–Answer dataset in the agriculture domain.

The dataset has been compiled from Krishi Call Center (KCC) Tamil Nadu records spanning the years 2020 to 2025. It is designed to support agricultural AI applications, Tamil language models, and domain-specific conversational systems.

---

## Dataset Information

- Language: Tamil  
- Domain: Agriculture  
- Source: KCC Tamil Nadu  
- Years Covered: 2020–2025  
- Format: Structured Question–Answer pairs  
- File Type: CSV  

---

## Data Source

The base data was curated from agricultural advisory interactions recorded under Krishi Call Center Tamil Nadu.

The original entries primarily consisted of farmer queries and advisory statements.

---

## Data Processing Methodology

### 1. Data Curation

- Filtered agriculture-related records (KccAns Column)  
- Cleaned noisy and incomplete entries  
- Standardized textual format  

### 2. Question Transformation

Many entries were originally in statement form. These were converted into proper question format using:

- Sarvam Base Model  
- Task automation pipeline  
- Prompt engineering  
- Few-shot prompting strategy  

This ensured consistent, natural, and grammatically correct Tamil question construction.

### 3. Structuring

The processed data was organized into structured Question–Answer pairs suitable for:

- Fine-tuning large language models  
- Retrieval-based QA systems  
- Agricultural chatbots  
- RAG pipelines  
- Domain-specific AI assistants  

---

## Use Cases

- Tamil agricultural chatbot development  
- Domain-specific LLM fine-tuning  
- Question answering systems  
- Rural advisory automation tools  
- Agricultural knowledge retrieval systems  

---

## Ethical Considerations

This dataset is derived from agricultural advisory interactions. Users are responsible for ensuring ethical and responsible use of the data.

Any sensitive or personal information, if present, should be handled in compliance with applicable data protection standards.

---

## Contributions

Contributions, improvements, and validation support are welcome.

Please open an issue or submit a pull request for suggestions or enhancements.

---

## License

- Research Use Only  

---

## Contact

For research collaborations or dataset inquiries, please raise an issue in this repository.
