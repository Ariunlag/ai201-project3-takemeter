# Planning Document

## Community

For this project, I chose the FIFA World Cup social media community, mainly public fan discussions on Threads. I chose this community because World Cup discussions generate a large volume of real-time, emotionally charged, and highly varied text. Fans react instantly to goals, refereeing decisions, player performances, and tournament narratives.

This makes it a strong fit for classification because the discourse naturally contains different communication styles: emotional reactions, evidence-based analysis, and strong opinions. These categories appear often and overlap enough to make classification challenging and meaningful.

---

## Labels

### 1. Reaction

Reaction posts are immediate emotional responses to events, players, or outcomes without attempting to explain or justify them.

Examples:

* "Salah saves Egypt!"
* "Cape Verde almost made me cry. What a game."

---

### 2. Analysis

Analysis posts use reasoning, evidence, statistics, or comparisons to explain an event, predict an outcome, or evaluate performance.

Examples:

* "Cape Verde drew Spain and Uruguay, so they now have a real shot at advancing."
* "Egypt have taken control of Group G with four points."

---

### 3. Hot Take

Hot take posts contain strong opinions, exaggerated claims, controversial judgments, or unsupported predictions.

Examples:

* "Nobody wants a halftime lasting 25 minutes."
* "Japan might win the World Cup."

---

## Hard Edge Cases

The hardest edge case will be posts that combine emotion with reasoning.

Example:
"Cape Verde belongs here. They tied Spain and Uruguay."

This could be reaction because it expresses admiration, but it also uses evidence. My rule will be to classify based on dominant intent. If evidence is used to support the claim, I will label it as analysis.

Another hard case is predictions with evidence.

Example:
"If Cape Verde beats Saudi Arabia and Spain draws Uruguay, they advance."

This will be labeled analysis because it uses structured reasoning instead of pure speculation.

---

## Data Collection Plan

I will collect posts manually from Threads using World Cup-related hashtags and trending posts.

Main sources:

* #WorldCup
* #FIFAWorldCup
* #WorldCup2026
* Team-specific discussions

My goal is:

* 70 reaction posts
* 70 analysis posts
* 60 hot take posts

This gives at least 200 examples.

If one label is underrepresented after 200 examples, I will intentionally search for posts that match that label and replace overrepresented examples to maintain balance. No single label will exceed 70% of the dataset.

---

## Evaluation Metrics

I will use:

### Accuracy

Measures overall correctness.

### Precision per class

Measures how often predictions for a label are correct.

### Recall per class

Measures how often the model successfully finds all examples of a label.

### F1-score

Balances precision and recall, which is important because some labels overlap.

### Confusion Matrix

Shows where the model confuses labels, especially between reaction and hot take, or analysis and hot take.

Accuracy alone is not enough because a model could perform well overall while failing on minority labels.

---

## Definition of Success

This classifier will be considered successful if:

* Overall accuracy is at least **75%**
* Average F1-score across all classes is at least **0.70**
* No class has F1-score below **0.60**

For deployment in a real community tool, this would be good enough because it would reliably separate emotional posts, analytical posts, and opinion-driven posts most of the time.

The model would be especially useful for content filtering, trend analysis, and fan sentiment analysis.

---

## AI Tool Plan

### Label Stress-Testing

Before final annotation, I will use ChatGPT to generate 5–10 posts that sit between two labels to test whether my label boundaries are clear.

If I cannot classify them consistently, I will refine the label definitions.

---

### Annotation Assistance

I used ChatGPT to help pre-label some posts during data collection.

However, I manually reviewed every label before adding it to the dataset.

I will keep track of all AI-assisted labels for disclosure in the final report.

---

### Failure Analysis

After evaluation, I will provide incorrect predictions to ChatGPT and ask it to identify failure patterns.

I will specifically look for:

* reaction vs hot take confusion
* analysis vs hot take confusion
* very short posts with weak signal

I will manually verify all identified patterns before writing the final evaluation report.
