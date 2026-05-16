The NLP pipeline is implemented in:

```
company/backend/app/modules/nlp/
```

## Purpose
Classify patient complaint text into a **medical specialty** using a fine‑tuned DistilBERT model.  
If confidence is low, the system asks for clarification.

---

## Core Flow

1) **Normalize text**
- Uses normalization rules to clean and correct input.
- Keeps trace of preprocessing steps.

2) **Run model inference**
- Model artifacts are loaded from:
  ```
  app/assets/nlp_models/distilbert-specialty
  ```
- Uses HuggingFace `AutoTokenizer` + `AutoModelForSequenceClassification`.

3) **Rank predictions**
- Top 3 candidates extracted from softmax probabilities.

4) **Clarification logic**
A prediction is accepted only if:
- confidence ≥ `minConfidence`
- (top1 - top2) ≥ `ambiguityDelta`

Otherwise, a clarification prompt is returned with quick replies.

---

## Artifacts
Loaded from:
```
app/assets/nlp_models/distilbert-specialty
```

Includes:
- `label_to_id.json`
- `labels.json`
- `thresholds.json`
- `model_version.txt`

---

## Failure Handling
If model loading fails, the backend runs in **fallback mode**:
- NLP disabled
- Manual specialty selection expected

---

## Key Module
- `inference.py` — end‑to‑end NLP service and model loading