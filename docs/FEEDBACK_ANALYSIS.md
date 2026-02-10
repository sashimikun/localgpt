# Analyzing Large Feedback Datasets with LocalGPT

This guide explains how to use LocalGPT to analyze large datasets (e.g., 30k rows of user feedback) and categorize them into actionable tasks.

## The Challenge

Large datasets (30k rows) are too big to fit into the context window of most LLMs. Attempting to paste the entire file into a chat will fail or be truncated. Additionally, long-running processes can be interrupted or hit API limits.

## The Solution: Robust, Incremental Processing

LocalGPT uses a "Skill" to guide this process. The strategy is:
1.  **Sample**: Analyze a small subset (e.g., 50-100 rows) to identify patterns and categories.
2.  **Automate**: Generate a Python script that processes the dataset incrementally (batch by batch) and saves progress.

## Setup

1.  Copy the `skills/feedback-analysis` directory to your workspace skills folder:
    ```bash
    cp -r skills/feedback-analysis ~/.localgpt/workspace/skills/
    ```
2.  Ensure you have Python 3 installed:
    ```bash
    python3 --version
    ```
3.  Restart LocalGPT or start a new session.

## Workflow

### 1. Start the Analysis
Tell LocalGPT you want to analyze a file:
> "I have a large CSV file `feedback.csv` with 30k rows. Help me analyze it."

LocalGPT will trigger the `feedback-analysis` skill.

### 2. Inspect and Sample
LocalGPT will ask to inspect the file. It will use tools to:
- Check the file size (`ls -lh`).
- Count the lines (`wc -l`).
- Read the first few lines to understand the structure (`head`).
- Create a sample file (`head -n 100 ...`).

### 3. Define Categories
LocalGPT will read the sample and propose categories, for example:
- **Bug Reports**: Crashes, errors, glitches.
- **Feature Requests**: New ideas, enhancements.
- **UX Issues**: Confusion, navigation problems.
- **Pricing/Billing**: Payment issues, refund requests.

You can refine these categories:
> "Add a category for 'Performance Issues' and rename 'UX Issues' to 'Usability'."

### 4. Generate Robust Script
Once categories are set, LocalGPT will write a Python script (e.g., `classify_feedback.py`) designed for large datasets. This script will:
- Read your input file.
- Check for an existing output file (checkpoint).
- **Resume** processing from where it left off (skipping already categorized rows).
- Process rows in **batches** (e.g., 100 at a time).
- Save results to the output file after each batch.
- Print progress updates.

### 5. Run and Review
LocalGPT will run the script for you (or ask you to run it).
```bash
python3 classify_feedback.py
```

If the script stops (e.g., due to a crash or user interruption), simply run it again. It will automatically detect the checkpoint and resume.

The output will be a summary like:
```
Resuming from row 12,400...
Processed batch 125/300 (Total: 12,500 rows)...
...
Final Summary (30,000 rows):
------------------
Bug Reports: 12,450 (41.5%)
Feature Requests: 8,200 (27.3%)
Usability: 5,100 (17.0%)
Performance: 3,000 (10.0%)
Uncategorized: 1,250 (4.2%)
```

## Advanced: Continuous Monitoring

To handle new feedback continuously ("constantly"), you can run the generated script periodically (e.g., via cron) or in a loop. Because the script supports incremental processing, it will only process new rows added to the input file.

Example loop:
```bash
while true; do
  python3 classify_feedback.py
  sleep 3600  # Run every hour
done
```

## Conclusion

By combining LocalGPT's reasoning with robust Python scripting, you can efficiently and reliably analyze massive datasets without hitting context limits or losing progress.
