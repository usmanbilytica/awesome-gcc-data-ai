# Awesome GCC Data & AI

A practical guide to building with data and AI in Saudi Arabia and the Gulf: where the open data is, which Arabic models and tools to use, how to evaluate them, and which rules apply.

Curated by [Usman Ahmad](https://github.com/usmanbilytica), Co-Founder & Global CEO of [Bilytica](https://bilytica.sa) (Riyadh). Pull requests are welcome.

> Why this list exists: most AI projects in the region don't fail because of the model. They fail because nobody knows where the right data is, which Arabic model fits, or which rules apply. This list puts those answers in one place.

## Contents

- [Open government data](#open-government-data)
- [Data rules and governance](#data-rules-and-governance)
- [Arabic language models](#arabic-language-models)
- [Evaluating Arabic AI](#evaluating-arabic-ai)
- [Arabic NLP tools](#arabic-nlp-tools)
- [Text-to-SQL and analytics](#text-to-sql-and-analytics)
- [Communities](#communities)
- [Contributing](#contributing)

## Open government data

### Saudi Arabia
- [Saudi Open Data Portal](https://open.data.gov.sa): the national open data platform, run under SDAIA, with datasets from government entities.
- [GASTAT](https://www.stats.gov.sa): General Authority for Statistics, the official source for national statistics.
- [SDAIA](https://sdaia.gov.sa): Saudi Data and AI Authority, the national data and AI regulator.
- [Saudi Arabia AI Statistics 2026](https://github.com/saudiwe/saudi-arabia-ai-statistics-2026): open dataset (CSV/JSON, CC BY 4.0) of official Saudi AI-economy indicators — 24,693 AI commercial registrations (+31% YoY), establishment adoption, public awareness and talent — compiled from the Ministry of Commerce, SDAIA and GASTAT. DOI: https://doi.org/10.5281/zenodo.25190857

### United Arab Emirates
- [Bayanat](https://bayanat.ae): the UAE's official open data portal, with federal and emirate-level datasets.
- [Dubai Pulse](https://www.dubaipulse.gov.ae): Dubai's data platform, including datasets recognised as reference registers under the Dubai Data Law.
- [FCSC Open Data](https://opendata.fcsc.gov.ae): federal statistics from the UAE Federal Competitiveness and Statistics Centre.

## Data rules and governance

Read these before any data or AI project with a Saudi public-sector client.

- [National Data Governance Policies (NDMO)](https://sdaia.gov.sa/ndmo/Files/PoliciesEn001.pdf): data classification, sharing, open data, freedom of information and personal data.
- [Data Management and Personal Data Protection Standards](https://sdaia.gov.sa/en/SDAIA/about/Documents/DataManagementPersonalDataProtectionStandards.pdf): the 15 domains Saudi public entities must implement.
- [Personal Data Protection Law (PDPL)](https://dgp.sdaia.gov.sa/wps/portal/pdp/knowledgecenter/details/PDPL2/): the law and implementing regulations, via SDAIA's Data Governance Platform.
- [AI Ethics Principles](https://sdaia.gov.sa/en/SDAIA/about/Documents/ai-principles.pdf): SDAIA's principles for building and using AI.
- [NCA legislation](https://nca.gov.sa/en/legislation/): National Cybersecurity Authority controls, which apply alongside data rules.

A simple way to remember it: PDPL covers personal data, NDMO covers how government data is managed and classified, and NCA covers security. Most real datasets touch all three.

Tools:
- [gulf-pii-scanner](https://github.com/usmanbilytica/gulf-pii-scanner): finds Saudi and UAE personal data (National ID, Iqama, Emirates ID, IBAN, mobile) in tables with check-digit validation, a first step for PDPL data classification.
- [zatca-qr-lint](https://github.com/usmanbilytica/zatca-qr-lint): checks ZATCA e-invoice QR codes in bulk for byte-length, encoding, VAT number, timestamp and amount mistakes.

## Arabic language models

Open-weight model families from the region, on Hugging Face.

| Family | Built by | Where |
|---|---|---|
| ALLaM | HUMAIN (Saudi Arabia) | [ALLaM-AI](https://huggingface.co/ALLaM-AI), mirrored at [humain-ai](https://huggingface.co/humain-ai) |
| Falcon and Falcon-H1 Arabic | TII (Abu Dhabi) | [tiiuae](https://huggingface.co/tiiuae) |
| Jais | Inception, MBZUAI (Abu Dhabi) | [inceptionai](https://huggingface.co/inceptionai) |
| Fanar | QCRI (Qatar) | [QCRI](https://huggingface.co/QCRI) |
| SILMA | SILMA AI | [silma-ai](https://huggingface.co/silma-ai) |
| AceGPT | FreedomIntelligence | [FreedomIntelligence](https://huggingface.co/FreedomIntelligence) |

Tips from practice:
- Check the licence on each model card before commercial use. They differ, and some previews are research-only.
- Test in the dialect your users actually write. A model that does well in Modern Standard Arabic can drop sharply in Gulf dialect.
- Arabic text usually produces more tokens than English, so budget context length and cost with real Arabic prompts.

## Evaluating Arabic AI

- [Open Arabic LLM Leaderboard](https://huggingface.co/spaces/OALL/Open-Arabic-LLM-Leaderboard): the main public ranking of Arabic LLMs, run by 2A2I, TII and Hugging Face.
- [Gulf Text-to-SQL Bench](https://github.com/usmanbilytica/arabic-text-to-sql-bench): the same business questions in English, MSA and Gulf dialect, scored by whether the SQL returns the right rows. Also on [Hugging Face](https://huggingface.co/datasets/usmanbilytica/gulf-text-to-sql-bench) and [Kaggle Benchmarks](https://www.kaggle.com/benchmarks/tasks/usmanahmad/gulf-text-to-sql).
- [lighteval](https://github.com/huggingface/lighteval): Hugging Face's evaluation toolkit, used for running Arabic benchmark suites.

## Arabic NLP tools

- [CAMeL Tools](https://github.com/CAMeL-Lab/camel_tools): morphology, dialect identification, named entities and sentiment, from NYU Abu Dhabi.
- [AraBERT](https://github.com/aub-mind/arabert): widely used Arabic BERT models for classification and search.
- [MARBERT](https://github.com/UBC-NLP/marbert): BERT models trained on dialectal Arabic and MSA, strong on social media text.
- [PyArabic](https://github.com/linuxscout/pyarabic): small, dependable helpers for Arabic text (diacritics, normalisation, tokenising).
- [klaam](https://github.com/ARBML/klaam): Arabic speech recognition and text-to-speech from ARBML.
- [arabic-name-match](https://github.com/usmanbilytica/arabic-name-match): matches person names across Arabic and English spellings (KYC, patient records, master data), with a labelled benchmark.

For classification, an Arabic encoder such as AraBERT or MARBERT is often cheaper and as accurate as a large generative model.

## Text-to-SQL and analytics

Asking business data questions in Arabic is one of the most requested AI use cases in the region.

- [Spider](https://github.com/taoyds/spider): the classic cross-domain Text-to-SQL benchmark.
- [Spider 2.0](https://github.com/xlang-ai/Spider2): harder, enterprise-style Text-to-SQL tasks.
- [sqlglot](https://github.com/tobymao/sqlglot): translates SQL between dialects, useful when your gold queries and your warehouse differ.
- [Vanna](https://github.com/vanna-ai/vanna): open-source framework for chatting with your SQL database.
- [SQLCoder](https://github.com/defog-ai/sqlcoder): open models fine-tuned for Text-to-SQL.
- [qiyas](https://github.com/usmanbilytica/qiyas): a small semantic layer that compiles metric definitions into SQL that cannot double count (fan and chasm traps), with English and Arabic (RTL) reports. Giving an LLM measures instead of raw joins removes a whole class of wrong answers.

Calendars:
- [hijridate](https://github.com/dralshehri/hijridate): converts between Gregorian and the Umm al-Qura Hijri calendar used officially in Saudi Arabia.
- [gulf-date-dim](https://github.com/usmanbilytica/gulf-date-dim): a ready-made date dimension for BI with Hijri dates, each GCC country's weekend history, Saudi holidays and Ramadan flags, as CSV, SQL or pandas.

## Communities

- [Hugging Face](https://huggingface.co): follow [2A2I](https://huggingface.co/2A2I), [OALL](https://huggingface.co/OALL) and the model teams above for Arabic AI releases.
- [Gulf Minds: AI, ML & Data Talks](https://www.meetup.com/gulf-minds-ai-ml-data-talks/): Dubai-based meetup group for AI, ML and data.
- [DataTalks.Club](https://datatalks.club): free global data and ML community with courses, talks and a Slack.
- [MLOps Community](https://mlops.community): practitioners running ML and AI in production.

## Contributing

Pull requests are welcome. Please add one item per PR, with a one-line description that says what it is and why it's useful, and link to the official source. Items should be relevant to building with data or AI in Saudi Arabia or the GCC.

## Licence

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): you can copy and reuse this list freely.
