# IPS-RG

## Project overview

This project uses the `grouped_summary.ipynb` Jupyter notebook to analyze stakeholder challenges and requirements for City of Syracuse Code Enforcement programs. It uses the OpenAI API to normalize records, classify them into a fixed set of categories, flag records that need human review, and produce grouped stakeholder summaries.

The AI-generated classifications and summaries are analysis aids. Review them before use; they are not legal or regulatory guidance.

## Inputs

Place these CSV files in the `data/` directory:

- `challenges.csv` — must include `pain_points`, `department`, `focus_group`, `source`, `sentiment`, and `final_category`.
- `requirements.csv` — must include `expectations`, `department`, `focus_group`, `source`, `sentiment`, and `final_category`.

The notebook generates record IDs, skips empty records during normalization, and assigns missing categories before processing.

## Setup and run

1. Install Python and Jupyter, then install the notebook dependencies:

   ```bash
   pip install openai python-dotenv pandas openpyxl pydantic tqdm
   ```

2. Create a `.env` file in the project directory with an OpenAI API key:

   ```dotenv
   OPENAI_API_KEY=your_api_key
   ```

   Alternatively, set `OPENAI_ADMIN_KEY`. The model defaults to `gpt-5.4`; set `OPENAI_MODEL` in `.env` to use another model. Keep credentials out of notebook cells and source control.

3. Open `grouped_summary.ipynb` in Jupyter and run its cells from top to bottom. Normalization batches contain up to 10 records from the same department, focus group, and source category.

**Data handling:** The notebook sends source records to the OpenAI API for normalization and summaries. Run it only with data that is authorized for this processing.

## Outputs

The notebook writes these files in the project directory:

- `Grouped - Requirement Gathering.xlsx` — grouped requirement-gathering output.
- `Requirement Gathering - Normalized Results.xlsx` — normalized records and review information.
- `Requirement Gathering - AI Summaries.xlsx` — stakeholder summaries in separate `challenges` and `requirements` sheets. Full-workbook summaries are enabled by default; set `RUN_FULL_SUMMARY = False` in the notebook to skip them.

Check the AI review-status fields and verify generated results before relying on them.
