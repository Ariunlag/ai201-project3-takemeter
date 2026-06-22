# FIFA World Cup Community Post Classifier

## Project Overview

This project builds a text classifier for FIFA World Cup social media posts. The goal is to classify fan posts into three distinct categories based on how people communicate during live tournament events.

The World Cup fan community is highly active and emotionally expressive, making it a strong classification task because the discourse naturally mixes emotion, reasoning, and strong opinion.

This classifier focuses on three labels:

* **reaction** → emotional or immediate responses
* **analysis** → reasoning-based interpretation using evidence
* **hot_take** → strong opinions, exaggerated claims, or unsupported predictions

---

## Community Choice

I chose the FIFA World Cup fan community because sports discussions are fast-moving, highly emotional, and diverse in style. Fans constantly post live reactions, strategic analysis, and controversial opinions.

This makes it a strong fit for classification because the distinctions between these communication types matter for sentiment analysis, trend detection, and community moderation.

---

## Label Taxonomy

### Reaction

Immediate emotional responses without explanation.

Examples:

* "Salah saves Egypt!"
* "Cape Verde almost made me cry."

---

### Analysis

Posts using evidence, comparisons, or reasoning.

Examples:

* "Cape Verde drew Spain and Uruguay, so they now have a real shot at advancing."
* "Egypt have taken control of Group G."

---

### Hot Take

Strong opinions, exaggerated claims, or unsupported predictions.

Examples:

* "Nobody wants a 25-minute halftime."
* "Japan might win the World Cup."

---

## Dataset

Source:
Public World Cup discussions collected manually from Threads.

Search terms:

* #WorldCup
* #FIFAWorldCup
* #WorldCup2026

Total examples: **214**

Dataset file:
`worldcup_dataset.csv`

Columns:

* `text`
* `label`
* `notes`

### Label Distribution

| Label    | Count |
| -------- | ----: |
| reaction |   108 |
| analysis |    56 |
| hot_take |    50 |

No label exceeds 70% of the dataset.

---

## Difficult Examples

### Example 1

Post:
"Cape Verde belongs here. They tied Spain and Uruguay."

Possible labels:

* reaction
* analysis

Decision:
**analysis**

Reason:
The evidence is used to justify the statement.

---

### Example 2

Post:
"Cabo Verde holding Spain and Uruguay to draws is nothing short of a miracle."

Possible labels:

* analysis
* hot_take

Decision:
**hot_take**

Reason:
The exaggerated phrasing is the dominant intent.

---

### Example 3

Post:
"What does a tie mean? Did Cape Verde do good?"

Possible labels:

* reaction
* analysis

Decision:
**analysis**

Reason:
The post asks for interpretation.

---

## Baseline Model

Base model:
Groq zero-shot classification prompt

The baseline used prompt engineering only, without fine-tuning.

Prompt included:

* label definitions
* instruction to output one label only

---

## Baseline Results

Overall Accuracy: **78.8%**

### Per-Class Metrics

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| analysis |      1.00 |   0.78 | 0.88 |
| hot_take |      0.75 |   0.43 | 0.55 |
| reaction |      0.73 |   0.94 | 0.82 |

### Baseline Reflection

The baseline performed well on reaction and analysis but struggled with hot_take. The low hot_take recall suggests that the model often confuses strong opinions with emotional reactions or analytical statements.

My hypothesis is that fine-tuning will improve hot_take recognition by learning the specific style of sports discourse in this dataset.

---

## Fine-Tuning Setup

Base model: `distilbert-base-uncased`

Platform: Google Colab with T4 GPU

Training hyperparameters:

* Epochs: 3
* Learning rate: 2e-5
* Batch size: 16

I used these default settings because the dataset is small, with 214 examples. Three epochs gave the model enough passes over the data without making the training setup unnecessarily complex or increasing the risk of overfitting too much.

---

## Fine-Tuned Results

Overall Accuracy: **48.5%**

### Per-Class Metrics

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| analysis |      0.40 |   0.67 | 0.50 |
| hot_take |      0.00 |   0.00 | 0.00 |
| reaction |      0.56 |   0.59 | 0.57 |

---

## Model Comparison

| Model                     | Accuracy |
| ------------------------- | -------: |
| Zero-shot Baseline (Groq) |    0.788 |
| Fine-tuned DistilBERT     |    0.485 |

Fine-tuning resulted in a regression of **0.303**. The zero-shot Groq baseline performed better than the fine-tuned DistilBERT model.

---

## Fine-Tuned Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True Label | Predicted analysis | Predicted hot_take | Predicted reaction |
| ---------- | -----------------: | -----------------: | -----------------: |
| analysis   |                  6 |                  0 |                  3 |
| hot_take   |                  2 |                  0 |                  5 |
| reaction   |                  7 |                  0 |                 10 |

The model never predicted `hot_take`, which caused the hot_take F1-score to collapse to 0.00.

---

## Error Analysis

### Wrong Prediction 1

Post:
"I really want to see an African or Asian nation win this World Cup."

True label: `reaction`
Predicted label: `analysis`

This post is mainly a personal desire, so it should be reaction. The model likely confused the reference to a group of nations with a broader analytical statement.

### Wrong Prediction 2

Post:
"No football like Spanish football."

True label: `hot_take`
Predicted label: `reaction`

This is a short, strong opinion with no supporting evidence, so it fits hot_take. The model treated it as general emotional praise instead.

### Wrong Prediction 3

Post:
"That free kick should have counted."

True label: `hot_take`
Predicted label: `analysis`

This is an unsupported officiating judgment, so it belongs in hot_take. The model interpreted the statement as a factual match evaluation.

---

## Failure Pattern Analysis

The main failure pattern is that the fine-tuned model did not learn the `hot_take` class. It predicted only `analysis` and `reaction`, even when the true label was hot_take.

This suggests that the boundary between emotional reaction and strong opinion was difficult for a small DistilBERT model to learn from only 214 examples. The model appears to rely on surface cues such as emotional wording or topic terms instead of learning whether a post is making an unsupported claim.

To improve this, I would collect more hot_take examples, especially short opinionated posts, sarcastic posts, and officiating complaints. I would also tighten the label definition so that unsupported judgments are more consistently separated from emotional reactions.

---

## Sample Classifications

| Post                                                                | Predicted Label | Confidence | Notes                                                                              |
| ------------------------------------------------------------------- | --------------- | ---------: | ---------------------------------------------------------------------------------- |
| "Egypt have taken control of Group G."                              | analysis        |       0.37 | Correct. This is reasonable because the post summarizes group standings.           |
| "No football like Spanish football."                                | reaction        |       0.36 | Incorrect. This should be hot_take because it is a broad opinion.                  |
| "That free kick should have counted."                               | analysis        |       0.35 | Incorrect. This should be hot_take because it is an unsupported officiating claim. |
| "Mexico scoring the first goal in the World Cup felt like a dream." | analysis        |       0.38 | Incorrect. This should be reaction because it describes emotion.                   |

---

## Reflection: Intended vs. Learned Behavior

I intended the model to learn the difference between emotional reactions, evidence-based analysis, and unsupported strong opinions. The baseline LLM understood these distinctions fairly well from the prompt alone, but the fine-tuned DistilBERT model did not capture the same boundary.

The model mostly learned a rough split between analysis-like posts and reaction-like posts, but it failed to represent hot_take as a separate class. This shows that my dataset probably did not contain enough clear and diverse hot_take examples for a small model to learn that label.

---

## AI Usage

I used ChatGPT in several parts of this project.

First, I used it for label stress-testing. I asked it to help check whether my labels were mutually exclusive and to identify posts that could sit between reaction, analysis, and hot_take. I revised my decision rules after seeing that some posts mixed emotion with evidence.

Second, I used ChatGPT for annotation assistance. I pasted batches of raw Threads posts and asked it to clean them into CSV format with labels. I then reviewed the labels manually and corrected examples where the boundary seemed wrong.

Third, I used ChatGPT for failure analysis. After the fine-tuned model produced wrong predictions, I used the error list to identify patterns such as the model collapsing on hot_take and confusing short emotional posts with analysis.

---

## Spec Reflection

The spec helped guide the project by forcing me to define labels before collecting data. This made the annotation process more consistent and helped me avoid vague labels like “good” or “bad.”

One way my implementation diverged from the original plan was the label distribution. I originally expected a more even distribution, but real World Cup posts were heavily reaction-based. I had to intentionally collect more analysis and hot_take examples to keep the dataset from being dominated by reaction.
