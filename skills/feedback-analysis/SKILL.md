---
name: feedback-analysis
description: "Analyze large feedback datasets (30k rows) and categorize them."
user-invocable: true
disable-model-invocation: false
metadata:
  openclaw:
    emoji: "📊"
    requires:
      anyBins: ["python", "python3"]
---

# Feedback Analysis Skill

This skill helps you analyze large feedback datasets (e.g., CSV, JSON) and categorize them into actionable tasks.

## Usage

Invoke this skill when the user asks to analyze feedback or large datasets.

## Process

1. **Inspect Data**:
   - Ask the user for the file path if not provided.
   - Use `ls -lh` to check the file size.
   - use `head` to peek at the first few lines and understand the format (CSV headers, JSON structure).
   - Count the lines using `wc -l`.

2. **Sampling Strategy (for large datasets > 1000 rows)**:
   - Do NOT try to read the entire file into memory or context.
   - Create a sample file with the first 50-100 rows using `head -n 100 filename > sample.txt`.
   - Read the sample file.

3. **Category Discovery**:
   - Analyze the sample data to identify recurring themes, issues, or request types.
   - Propose a set of categories/tasks based on this analysis.
   - Ask the user to confirm or refine these categories.

4. **Classification Script Generation**:
   - Once categories are agreed upon, write a Python script to process the full dataset.
   - The script should:
     - Read the input file row by row.
     - Classify each row into one of the categories.
     - (Optional) Use a simple keyword-based approach for speed, or an API call to an LLM for accuracy (if API keys are available in env vars).
     - Count the frequency of each category.
     - Output a summary report (e.g., "Bug Reports: 1200", "Feature Requests: 500").
     - Optionally save the categorized data to a new file (e.g., `feedback_categorized.csv`).

5. **Execution**:
   - Run the script using `python3 script_name.py`.
   - Read the output/report.
   - Present the findings to the user.

## Tips for Categorization

- **Keywords**: Look for words like "crash", "error", "slow" (Bugs), "add", "feature", "wish" (Features), "login", "password" (Account).
- **Sentiment**: If the user wants sentiment analysis, include that in the script logic.
- **Ambiguity**: If a row fits multiple categories, pick the primary one or mark as "Uncategorized/Complex".
