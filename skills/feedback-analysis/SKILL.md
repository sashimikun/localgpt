---
name: feedback-analysis
description: "Analyze large feedback datasets (30k+ rows) and categorize them into tasks"
user-invocable: true
disable-model-invocation: false
command-dispatch: tool
command-tool: bash
metadata:
  openclaw:
    emoji: "📊"
    always: false
    requires:
      anyBins: ["python", "python3"]
---

# Feedback Analysis Skill

This skill helps you analyze large feedback datasets (CSV, JSON, or text files) and categorize them into actionable tasks.

## Process Overview

1.  **Inspect Data**: Check the file format and size.
2.  **Sample & Discover**: Read a small sample (50-100 rows) to identify common themes and categories.
3.  **Define Taxonomy**: Create a clear list of categories/tags based on the sample.
4.  **Automate Classification**: Write a Python script to process the full dataset using the defined taxonomy.

## Instructions

### Step 1: Inspect Data

Ask the user for the path to the feedback file. Use `ls -lh` to check the file size and `wc -l` to check the line count.

If the file is small (< 1000 lines), you can offer to read it directly.
If the file is large (> 1000 lines), explain that reading it all at once might exceed context limits, and propose the sampling strategy.

### Step 2: Sample & Discover

Read the first 50-100 lines of the file using `head -n 100 <filename>`.

Analyze the sample to identify:
-   **Core Themes**: What are users complaining about or asking for?
-   **Actionable Tasks**: Can these be mapped to engineering tasks (e.g., "Fix login bug", "Add dark mode")?
-   **Sentiment**: Is the feedback generally positive, negative, or neutral?

### Step 3: Define Taxonomy

Propose a set of categories/tags to the user. For example:
-   `Bug Report`: Something is broken.
-   `Feature Request`: New functionality.
-   `Usability Issue`: Confusing UI/UX.
-   `Performance`: Slowness or lag.
-   `Other`: Uncategorized.

Ask the user to confirm or refine these categories.

### Step 4: Automate Classification

Once the categories are agreed upon, write a Python script to process the entire file.

The script should:
1.  Read the input file line by line (or in chunks).
2.  Apply a classification logic. This could be:
    -   **Keyword Matching**: Simple and fast (e.g., if "slow" in text -> "Performance").
    -   **LLM API**: If the user has an API key, the script can call an LLM for each row (slower/costly but accurate).
    -   **Local Embeddings**: Use a local model (e.g., `sentence-transformers`) if available.
3.  Output the results to a new file (e.g., `feedback_categorized.csv`) with a new "Category" column.

**Example Python Script Structure (Keyword Based):**

```python
import csv
import sys

def classify(text):
    text = text.lower()
    if "slow" in text or "lag" in text: return "Performance"
    if "error" in text or "crash" in text: return "Bug Report"
    if "add" in text or "feature" in text: return "Feature Request"
    return "Other"

input_file = sys.argv[1]
output_file = "categorized_feedback.csv"

with open(input_file, 'r') as f_in, open(output_file, 'w', newline='') as f_out:
    reader = csv.DictReader(f_in)
    fieldnames = reader.fieldnames + ['Category']
    writer = csv.DictWriter(f_out, fieldnames=fieldnames)
    writer.writeheader()

    for row in reader:
        row['Category'] = classify(row['feedback_text']) # Adjust column name
        writer.writerow(row)

print(f"Processed {input_file} -> {output_file}")
```

Offer to run the script for the user if they wish.

## Tips

-   **Iterate**: If the keyword approach is too simple, suggest using a local LLM or API.
-   **Visualize**: After classification, you can offer to generate a summary report (counts per category).
