# Exploring Elder Fraud Through NLP

**Author:** Addie Gemmell

**Date:** November 2026

Web Mining and Applied NLP | Project 06

## Overview

As a financial fraud analyst, I wanted to build on my previous project by exploring recurring vocabulary in elder fraud research. Specifically, I wanted to better understand how NLP could help identify themes associated with family intervention barriers.

## Data Sources

- [Original paper: Agents of Chaos](https://arxiv.org/abs/2602.20021)
- [Custom paper: I Don't Think It's a Scam](https://arxiv.org/abs/2611.24899)

Both sources are publicly available academic abstracts from arXiv.

## Methods

The project follows the EVTAL pipeline:

- Extract: Retrieve the original HTML using Requests.
- Validate: Confirm the required HTML elements exist.
- Transform: Extract metadata and clean text using BeautifulSoup and spaCy.
- Analyze: Calculate token frequencies and vocabulary diversity using Python, Matplotlib, and WordCloud.
- Load: Save structured results to a CSV file using Pandas.

## Technical Experiment

I modified the Analyze stage to display the top 12 tokens instead of the original 20.

### Prediction

I expected the chart to become less crowded without affecting the underlying token counts or vocabulary diversity.

### Results

The modified pipeline successfully displayed 12 tokens instead of 20. The cleaned token count remained 130, with 118 unique tokens and a type-token ratio of 0.9077.

This demonstrated that visualization settings can change how results are communicated without changing the underlying data.

[Technical modification commit](https://github.com/ajerineg-coder/nlp-06-nlp-pipeline-custom/commit/eb4a52d)

## Custom Application

I changed the source URL to a paper examining barriers families face when attempting to intervene in elder fraud situations.

I retained the modified visualization settings and applied the same NLP techniques to the new abstract.

## Results

| Metric | Original Abstract | Elder Fraud Abstract |
| --- | ---: | ---: |
| Abstract word count | 177 | 220 |
| Cleaned tokens | 130 | 159 |
| Unique tokens | 118 | 115 |
| Type-token ratio | 0.9077 | 0.7233 |
| Authors | 38 | 7 |

### Token Frequency

![Elder fraud token frequencies](images/fraud_top_tokens.png)

The frequency chart provides a structured view of recurring terminology within the abstract.

### Word Cloud

![Elder fraud word cloud](images/fraud_wordcloud.png)

The word cloud provides a more exploratory view of the vocabulary.

## Interpretation

I found it interesting that the elder fraud abstract was longer but contained fewer unique tokens than the original abstract. Its lower type-token ratio suggests greater repetition in vocabulary.

From a fraud analyst's perspective, identifying recurring terminology could help organize larger collections of fraud research and identify topics worth investigating further.

## Limitations and Next Steps

This analysis only examines one fraud-related abstract. Word frequency does not necessarily capture context, intent, or the severity of fraud risks.

In the future, I would like to analyze multiple fraud-related documents and explore bigrams to better understand how terms are used together.

## Reproduce the Analysis

From the project root, run:

    uv sync
    uv run python -m nlp.pipeline_web_html
    uv run python -m pytest

## Project Links

- [GitHub Repository](https://github.com/ajerineg-coder/nlp-06-nlp-pipeline-custom)
- [Custom Application Commit](https://github.com/ajerineg-coder/nlp-06-nlp-pipeline-custom/commit/a22aec0)
- [Original Example Repository](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Project Instructions](project-instructions.md)
- [Glossary](glossary.md)
- [NLP Evolution](nlp-evolution.md)
