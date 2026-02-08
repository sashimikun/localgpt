---
name: feedback-analysis
description: "Analyze large feedback datasets (30k+ rows), categorize them, and generate processing scripts."
user-invocable: true
disable-model-invocation: false
metadata:
  openclaw:
    emoji: "📊"
    requires:
      anyBins: ["python", "python3"]
---

# Feedback Analysis Skill

This skill helps you analyze large feedback datasets (e.g., CSV, JSON) and categorize them into actionable tasks. It focuses on robust, incremental processing to handle large files and prevent timeouts.

## Usage

Invoke this skill when the user asks to analyze feedback or large datasets, especially if they mention "large", "30k", "constantly", or "loop".

## Process

1. **Inspect Data**:
   - Ask the user for the file path if not provided.
   - Use `ls -lh` to check the file size.
   - Use `head` to peek at the first few lines and understand the format (CSV headers, JSON structure).
   - Count the lines using `wc -l`.

2. **Sampling Strategy**:
   - Do NOT try to read the entire file into memory or context.
   - Create a sample file with the first 50-100 rows using `head -n 100 filename > sample.txt`.
   - Read the sample file.

3. **Category Discovery**:
   - Analyze the sample data to identify recurring themes, issues, or request types.
   - Propose a set of categories/tasks based on this analysis.
   - Ask the user to confirm or refine these categories.

4. **Robust Script Generation**:
   - Once categories are agreed upon, write a **robust Python script** to process the full dataset.
   - The script MUST implement **checkpointing** and **incremental processing**:
     - Check for an existing output file (e.g., `feedback_categorized.csv`) to determine how many rows have already been processed.
     - Skip already processed rows in the input file.
     - Process the remaining rows in batches (e.g., 100 rows at a time).
     - Append results to the output file after each batch.
     - Print progress updates (e.g., "Processed 500/30000 rows...").
     - Handle errors gracefully (e.g., skip malformed rows, log errors to a file).
   - Classification logic:
     - Use keyword matching (fast) or API calls (slow but accurate).
     - If using API calls, implement rate limiting and retry logic.

5. **Execution**:
   - Run the script using `python3 script_name.py`.
   - If the script stops or is interrupted, run it again to resume from the last checkpoint.
   - Read the final summary report.
   - Present the findings to the user.

## Tips for Robustness

- **Checkpointing**: Always save progress. If the script crashes after 10,000 rows, the next run should start at row 10,001.
- **Batching**: Write to disk every N rows (e.g., 100) to minimize data loss.
- **API Limits**: If using LLM APIs, add `time.sleep()` between calls to avoid rate limits.
