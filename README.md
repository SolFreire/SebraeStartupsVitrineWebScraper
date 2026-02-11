# Sebrae Startups Vitrine Scraper

## Overview

This project is a Python-based web scraper designed to collect structured startup data from the **Sebrae Startups Vitrine** platform. The scraper extracts information directly from JSON data embedded inside the website’s HTML and converts it into structured datasets suitable for analysis, research, or data pipeline integration.

The implementation focuses on reliability, fault tolerance, and scalability, using retry logic, adaptive delays, and error classification strategies to ensure consistent data collection.

---

## Features

- Automated extraction of startup data from Sebrae Vitrine pages  
- Regex-based parsing of embedded JSON content  
- Retry mechanism for handling unstable network requests  
- Circuit breaker pattern to prevent excessive failed requests  
- Adaptive delay and backoff strategy to reduce blocking risks  
- Structured output ready for analysis or storage  
- Progress tracking using tqdm  

---

## Data Collected

The scraper extracts the following fields:

- Type  
- Name  
- City  
- State  
- Location (City/State combined)  
- Website URL  
- Email  
- Phone  
- Startup maturity level  
- Business segment  
- Description  
- Image URL  
- Source page number  

---



## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/sebrae-vitrine-scraper.git
cd sebrae-vitrine-scraper
```
Install dependencies:

```bash
pip install -r requirements.txt
```

Usage example:

```python
from scraper import VitrineSebraeScraper

scraper = VitrineSebraeScraper()
dados = scraper.executar_scraping(pagina_inicial=1, pagina_final=10)

print(len(dados))
```

---
## Configuration

Key parameters can be adjusted inside the scraper class:
- TOTAL_PAGES → Total number of pages available
- DELAY_BETWEEN_REQUESTS → Base delay between requests
- MAX_RETRIES → Number of retries for failed HTTP requests 
- MAX_FALHAS_CONSECUTIVAS → Circuit breaker limit
- TIMEOUT → HTTP request timeout


---




