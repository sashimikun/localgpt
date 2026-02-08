# Analyzing Large Feedback Datasets with LocalGPT

This guide explains how to use LocalGPT to analyze large datasets (e.g., 30,000+ rows of user feedback) and categorize them into actionable tasks.

## Overview

LocalGPT operates locally and has a context window limit (typically around 100k-200k tokens depending on the model). Analyzing 30k rows of feedback directly in one prompt is not feasible. Instead, we use a **Sampling & Automation** strategy.

## The Strategy

1.  **Sample**: Read a small subset of the data (e.g., 50-100 rows).
2.  **Analyze**: Use LocalGPT to identify recurring themes and define a taxonomy (categories).
3.  **Automate**: Generate a script (Python) to classify the full dataset based on these categories.

## Using the `feedback-analysis` Skill

We have included a specialized skill `feedback-analysis` to automate this workflow.

### Prerequisites

-   LocalGPT installed.
-   Python 3 installed (for the generated script).
-   A dataset file (CSV, JSON, or text).

### Step-by-Step Guide

1.  **Start LocalGPT**:
    ```bash
    localgpt chat
    ```

2.  **Invoke the Skill**:
    You can simply ask for help with your data:
    > "Help me analyze this large feedback file: /path/to/feedback.csv"

    Or invoke the skill directly:
    > "/feedback-analysis"

3.  **Follow the Agent's Guidance**:
    The agent will:
    -   Check the file size.
    -   Read a sample (first ~100 lines).
    -   Propose categories (e.g., "Bug", "Feature Request", "Pricing").
    -   Ask for your approval or refinement of these categories.

4.  **Generate Classification Script**:
    Once categories are defined, the agent will write a Python script for you. This script will:
    -   Read your full dataset.
    -   Apply classification logic (keyword-based or advanced).
    -   Save the results to a new file (e.g., `categorized_feedback.csv`).

5.  **Run the Script**:
    You can ask the agent to run the script for you:
    > "Run the classification script now."

    Or run it yourself in a terminal:
    ```bash
    python3 classify_feedback.py /path/to/feedback.csv
    ```

## Advanced Classification Techniques

For higher accuracy than simple keyword matching, you can modify the generated script to use:

-   **Local Embeddings**: Use `sentence-transformers` to find semantic similarity to category descriptions.
-   **LLM API**: Call an external API (like OpenAI or Anthropic) for each row (requires an API key and may cost money).

LocalGPT can help you write these advanced scripts as well. Just ask:
> "Update the script to use sentence-transformers for better accuracy."

## Example Workflow

User: "I have a 30k row CSV of app reviews. Help me categorize them."

Agent: *Checks file size, reads first 50 rows.* "I see reviews about 'crashing', 'dark mode', and 'subscription costs'. I suggest these categories: Stability, Feature Request, Pricing, Usability. Does that look right?"

User: "Yes, also add 'Support' for customer service issues."

Agent: "Understood. I'll write a Python script to classify the reviews into: Stability, Feature Request, Pricing, Usability, Support. Here is the script..."

User: "Run it."

Agent: *Runs script.* "Done! Processed 30,000 rows. Results saved to `categorized_reviews.csv`."
