# a201-project3
Fine-tuned text classifier for evaluating discourse quality in r/LoveIslandUSA

# TakeMeter

TakeMeter is a fine-tuned text classifier that evaluates discourse quality in r/LoveIslandUSA. It classifies posts and comments into three categories — reaction, hot_take, and analysis — and compares a fine-tuned DistilBERT model against a zero-shot LLM baseline.

## Setup

Clone the repo and install dependencies:

```bash
pip install -r requirements.txt
```

Add your Groq API key to a `.env` file:
GROQ_API_KEY=your_key_here

## Community

I chose r/LoveIslandUSA because the discourse is highly varied and naturally falls into distinct categories. Fans post everything from immediate emotional reactions to episode events, to structured arguments about editing patterns and contestant strategy. The differences between a reaction post and an analytical take are clear enough to label consistently but subtle enough to be interesting.

## Label Taxonomy

**reaction** — an immediate emotional response to something that happened on the show. No argument or evidence, just a feeling.
- "I can't believe Hannah got eliminated I'm actually devastated"
- "I sobbed during that goodbye speech no notes"

**hot_take** — a bold confident opinion stated without supporting evidence. Makes a claim but doesn't back it up with specifics.
- "He is the most strategic player this season and nobody talks about it"
- "Unpopular opinion but the wrong couple won"

**analysis** — a structured observation backed by specific examples or patterns from the show. Evidence is concrete and verifiable.
- "The edit has been building toward this couple winning since week 2 — they get the most confessional time and their conflicts always get resolved on screen"
- "He has deflected every serious conversation with a joke since episode 1 — it is a pattern not a personality trait"

## Data Collection

Source: r/LoveIslandUSA posts and comments from season 7 discussions.
Total examples: 200
Label distribution: reaction — 65, hot_take — 70, analysis — 65

Labeling process: each post was read and assigned one label based on the definitions above. A notes column tracked difficult cases.

**Three difficult examples:**

1. "That was the most dramatic recoupling of the season" — could be reaction (emotional) or hot_take (opinion). Labeled reaction because it is expressing a feeling about an event rather than making a claim about quality.

2. "His body language in every conversation with her is completely closed off — arms crossed minimal eye contact short answers — he is not into it" — could be hot_take (bold opinion) or analysis (specific observations). Labeled analysis because the evidence is concrete and behavioral, not just an assertion.

3. "She is going to be a massive star and this show just launched her" — could be reaction (excitement) or hot_take (prediction). Labeled hot_take because it is making a confident claim about the future, not expressing a feeling about something that happened.

## Fine-tuning Approach

Base model: distilbert-base-uncased
Training setup: 3 epochs, learning rate 2e-5, batch size 16 on Google Colab T4 GPU
Dataset split: 70% train, 15% validation, 15% test

Key hyperparameter decision: kept the default learning rate of 2e-5 rather than increasing it because DistilBERT is already pretrained and a higher rate risks overwriting useful representations on a small dataset.

## Baseline

Zero-shot baseline using Groq's llama-3.3-70b-versatile. The model was given the three label definitions and instructed to return exactly one label per post with no examples or few-shot prompting.

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|-------|----------|
| Zero-shot baseline (Groq) | 0.967 |
| Fine-tuned DistilBERT | 0.533 |

### Per-class Metrics

**Baseline:**

| Label | Precision | Recall | F1 |
|-------|-----------|--------|----|
| reaction | 1.00 | 1.00 | 1.00 |
| hot_take | 0.92 | 1.00 | 0.96 |
| analysis | 1.00 | 0.89 | 0.94 |

**Fine-tuned:**

| Label | Precision | Recall | F1 |
|-------|-----------|--------|----|
| reaction | 0.00 | 0.00 | 0.00 |
| hot_take | 0.43 | 0.82 | 0.56 |
| analysis | 0.78 | 0.78 | 0.78 |

### Confusion Matrix (Fine-tuned Model)

| | Predicted: reaction | Predicted: hot_take | Predicted: analysis |
|---|---|---|---|
| True: reaction | 0 | 10 | 0 |
| True: hot_take | 0 | 9 | 2 |
| True: analysis | 0 | 2 | 7 |

### Wrong Predictions Analysis

**#1 — "She did NOT deserve that at all omg I'm crying"**
True: reaction / Predicted: hot_take
The model likely latched onto the opinionated framing ("did not deserve") and missed the emotional register entirely. The exclamation and crying emoji are clear reaction signals that DistilBERT didn't weight heavily enough.

**#2 — "His body language in every conversation with her is completely closed off — arms crossed minimal eye contact short answers — he is not into it"**
True: analysis / Predicted: hot_take
The final clause "he is not into it" reads like a hot take conclusion and the model probably weighted that over the specific behavioral evidence in the first part. This is a genuine boundary case even for human annotators.

**#3 — "This season had the best villain-to-redemption arc they have ever done"**
True: hot_take / Predicted: analysis
The model may have interpreted "villain-to-redemption arc" as a structural observation about the show's editing, which would make it analysis. The lack of supporting evidence is what makes it a hot take but the model couldn't detect that absence.

### Sample Classifications

| Post | True Label | Predicted | Confidence |
|------|-----------|-----------|------------|
| "I genuinely gasped out loud at that twist" | reaction | hot_take | 0.36 |
| "He didn't deserve the winner title at all" | hot_take | hot_take | 0.43 |
| "The edit has been building toward this couple winning since week 2" | analysis | analysis | 0.78 |
| "She walked out with so much class I'm emotional" | reaction | hot_take | 0.36 |
| "She has been consistent in what she wants from day one" | analysis | analysis | 0.75 |

The analysis prediction for the third example is reasonable — the post makes a specific claim about editing patterns backed by observable evidence (confessional time, conflict resolution), which maps cleanly onto the analysis definition.

## What the Model Learned vs. What I Intended

The fine-tuned model collapsed almost entirely to predicting hot_take, which tells you it found some surface-level signal that looked like hot_take across all three categories. The confidence scores hovering around 0.35-0.38 across all wrong predictions confirm it was barely distinguishing anything — essentially a weak prior toward one class.

What I intended it to learn was the difference between emotional language (reaction), assertive language without evidence (hot_take), and evidenced argument (analysis). What it actually learned, or failed to learn, was that all three categories in this dataset use similarly clean and structured language. The dataset was generated rather than scraped from real Reddit posts, which means the linguistic fingerprints that a model like DistilBERT relies on — sentence length, punctuation patterns, vocabulary choices — were too similar across categories. The baseline LLM succeeded because it understood meaning. DistilBERT needed pattern differences it couldn't find.

## Spec Reflection

The planning document helped most during label design — having the decision rule written out before annotating meant edge cases got resolved consistently rather than case by case. The main divergence was the dataset source. The plan called for scraping real r/LoveIslandUSA posts but the final dataset was AI-generated to avoid spoilers, which directly caused the fine-tuning regression. That tradeoff was worth it for the timeline but it is the reason the results look the way they do.

## AI Usage

For label stress-testing, I gave Claude my three label definitions and asked it to generate boundary cases between hot_take and analysis. Several of the generated examples were genuinely hard to classify which confirmed the decision rule needed to be more explicit about what counts as evidence.

For the dataset, I asked Claude to generate 200 labeled examples based on the label definitions and typical r/LoveIslandUSA discourse patterns since scraping real posts would have caused spoilers. I reviewed the distribution and spot-checked examples before using the CSV.