# TakeMeter — planning.md

---

## Community

I chose r/LoveIslandUSA because the discourse is highly varied and naturally falls into distinct categories. Fans post everything from immediate emotional reactions to episode events, to structured arguments about contestants' strategies and edits. This makes it a strong fit for a classification task — the differences between a reaction post and an actual analytical take are clear enough to label consistently but subtle enough to be interesting.

---

## Labels

**reaction**
An immediate emotional response to something that happened in the show. The post expresses a feeling rather than making an argument. No evidence or reasoning — just a response.
- Example 1: "I cannot believe he said that to her on national TV I'm sick"
- Example 2: "She is my favorite person this season I will not hear otherwise 😭"

**hot_take**
A bold, confident opinion stated without supporting evidence. The post makes a claim but doesn't back it up with specific observations or patterns from the show.
- Example 1: "Unpopular opinion but X is the most annoying contestant they've ever cast"
- Example 2: "X and Y have zero chemistry and everyone pretending otherwise is delusional"

**analysis**
A structured observation backed by specific examples, patterns, or evidence from the show. The post makes a point and supports it with something concrete — episode details, editing patterns, contestant behavior over time.
- Example 1: "The producers are clearly pushing X and Y as the winner couple — they've gotten the most confessional time for three episodes straight and their arguments always get resolved on screen"
- Example 2: "X has been playing both sides since week 1. They told Y they were loyal then immediately went to Z with the same speech. This is a strategy, not confusion"

---

## Hard Edge Cases

The hardest boundary is between hot_take and analysis. A post can make a bold claim AND cite one piece of evidence — which makes it feel like analysis but read like a hot take.

**Decision rule:** If the evidence would still support the claim if you removed the opinion framing, label it analysis. If the evidence feels cherry-picked or decorative — just enough to sound credible — label it hot_take. A single stat or throwaway example without broader reasoning = hot_take.

**Example ambiguous post:** "X is only popular because they're pretty, their strategy has been nonexistent all season"
- Could be hot_take (bold unsupported opinion) or analysis (observing lack of strategy)
- Decision: hot_take — "nonexistent all season" is a vague claim, not a specific pattern of behavior

---

## Data Collection Plan

Source: r/LoveIslandUSA — post titles and top-level comments from recent season threads.
Target: at least 70 examples per label (210 total) to avoid class imbalance.
Collection method: manual copy-paste into a CSV with columns: text, label, notes.
If a label is underrepresented after 150 examples, I'll specifically look for posts of that type to balance the dataset before finishing annotation.

---

## Evaluation Metrics

I'll use overall accuracy plus per-class F1 for each label. Accuracy alone isn't enough because if the dataset is slightly imbalanced, a model that predicts the majority class most of the time can still look decent. Per-class F1 will show whether the model is actually learning all three distinctions or just getting good at one label.

I'll also use a confusion matrix to see which label pairs are getting confused — especially hot_take vs analysis, which is the hardest boundary.

---

## Definition of Success

A fine-tuned model that hits at least 70% overall accuracy and at least 0.65 F1 on each individual class would be genuinely useful. If the model is strong on reaction but can't distinguish hot_take from analysis, that's not a success — all three classes need to work. Anything above 85% accuracy on a 3-class subjective task would make me check for data leakage.

---

## AI Tool Plan

**Label stress-testing:** I'll give Claude my three label definitions and the edge case decision rule and ask it to generate 10 posts that sit at the hot_take/analysis boundary. If I can't classify them cleanly using my own rules, I'll tighten the definitions before annotating.

**Annotation assistance:** I'll use Claude to pre-label batches of 20-30 posts at a time by giving it my label definitions and asking for one label per post. I'll review and correct every pre-assigned label before adding it to the CSV — I won't skim.

**Failure analysis:** After fine-tuning, I'll paste my wrong predictions into Claude and ask it to identify any common patterns — post length, sarcasm, specific label pairs. I'll verify each pattern myself before including it in the evaluation report.