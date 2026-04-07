# API Ethics and Data Preparation

## Task 1 — Classify and Handle PII Fields

* `full_name`(Direct PII): I would drop this or pseudonymize it (replace with a random ID). Researchers don't need actual names to analyze health trends.
* `email` (Direct PII): I would drop it entirely. There's no reason for the research partner to contact the patients.
* `date_of_birth` (Indirect PII): I would mask this. Exact birthdays can be used to identify people, so I would convert it to just the birth year or a general age range (like 30-40).
* `zip_code` (Indirect PII): I would mask this by keeping only the first 3 digits. This gives the researchers the general geographic region without pointing to a specific neighborhood.
* `job_title` (Indirect PII): I would drop it or mask it. Very specific job titles can easily identify someone. If it's needed for the study, I'd generalize it to broader categories (like "Office Worker"). 
* `diagnosis_notes` (Indirect PII / PHI): I would mask/redact this. Doctors often type patient or family names directly into the notes, so we need to run a script to black out any names or locations before sharing.

## Task 2 — Audit the API Script for Ethical Compliance

**Violation 1: API Abuse / No Rate Limiting**
The script runs a loop 100 times instantly. Hammering a public API with requests as fast as possible degrades the server for everyone else and violates their Terms of Service, which will likely get our IP banned. We need to add a delay between requests.

```python
import requests
import time

API_URL = "[https://healthstats-api.example.com/records](https://healthstats-api.example.com/records)"
API_KEY = "free_tier_key_abc123"
records = []

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    
    # Pausing for 1 second between requests to respect the API server
    time.sleep(1) 

save_to_database(records)
```

**Violation 2: Ethical Violation / Permanent PII Storage**
The script saves the raw, uncleaned records permanently into the company database. This violates the principle of data minimization. We shouldn't store sensitive personal data forever, and we definitely need to clean/anonymize it before putting it in permanent storage.

```python
# Clean the sensitive data FIRST
cleaned_records = clean_pii_data(records)

# Only save the anonymized data permanently
save_to_database(cleaned_records)
```