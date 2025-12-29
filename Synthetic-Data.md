# Synthetic Data Generation

Testing healthcare applications requires data, but using real patient data is risky and heavily regulated. DHTI solves this by making it easy to generate realistic **synthetic data**.

## Synthea Integration
[Synthea](https://synthetichealth.github.io/synthea/) is a sophisticated tool that generates synthetic patients with realistic medical histories. DHTI integrates Synthea directly into the CLI.

### What can you do?
- **Generate Patients**: Create 10, 100, or 1000s of fake patients with varied conditions.
- **Specific Cohorts**: Ask for "female patients under 18 in Massachusetts".
- **Upload Automatically**: The CLI can generate data and immediately upload it to your local FHIR server.

```bash
# Generate 50 patients
npx dhti-cli synthea generate -p 50

# Upload them to your local DHTI instance
npx dhti-cli synthea upload
```

## MIMIC Data
For researchers who need de-identified *real* hospital data, DHTI also supports loading the **MIMIC-IV** demo dataset. This gives you access to rich ICU data structures for testing complex clinical scenarios.

> **Note**: MIMIC data is de-identified but derived from real events, offering a different kind of realism compared to Synthea's fully generated histories.
