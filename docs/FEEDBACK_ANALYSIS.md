# Analyzing Large Feedback Datasets with LocalGPT

This guide explains how to use LocalGPT to analyze large datasets (e.g., 30k rows of user feedback) and categorize them into actionable tasks.

## The Challenge

Large datasets (30k rows) are too big to fit into the context window of most LLMs. Attempting to paste the entire file into a chat will fail or be truncated.

## The Solution: Sampling & Automation

LocalGPT uses a "Skill" to guide this process. The strategy is:
1.  **Sample**: Analyze a small subset (e.g., 50-100 rows) to identify patterns and categories.
2.  **Automate**: Generate a Python script to process the entire dataset based on those categories.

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

### 4. Generate Classification Script
Once categories are set, LocalGPT will write a Python script (e.g., `classify_feedback.py`). This script will:
- Read your full dataset.
- Categorize each entry using keyword matching or advanced logic.
- Generate a summary report.
- (Optional) Save the categorized data to a new file.

### 5. Run and Review
LocalGPT will run the script for you (or ask you to run it).
```bash
python3 classify_feedback.py
```

The output will be a summary like:
```
Total Rows: 30,000
------------------
Bug Reports: 12,450 (41.5%)
Feature Requests: 8,200 (27.3%)
Usability: 5,100 (17.0%)
Performance: 3,000 (10.0%)
Uncategorized: 1,250 (4.2%)
```

## Advanced: Using LLM APIs for Classification

For higher accuracy, you can ask LocalGPT to write a script that calls an LLM API (like OpenAI or Anthropic) for each row.
*Note: This will incur costs and take longer.*

> "Modify the script to use the OpenAI API to classify each row. I have my API key in the environment."

## Conclusion

By combining LocalGPT's reasoning with Python's processing power, you can efficiently analyze massive datasets without hitting context limits.
