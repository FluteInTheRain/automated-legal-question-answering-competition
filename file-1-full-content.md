# File 1 - Technical Extraction (Formulas, Functions, API, Schemas)

Source PDF: screencapture-sites-google-view-ALQAC2026-2026-06-29-10_42_54.pdf

This file keeps only technical elements from the source document:
- labels and task outputs
- API endpoint and request/response shapes
- input/submission schemas
- evaluation definitions and formulas
- validation and hard constraints

## Tasks

### Output Labels (as listed in overview)
- A_WIN
- PARTIAL_A_WIN
- PARTIAL_B_WIN
- B_WIN

## Data Resources

### Case Query Input (JSON shape)
```json
{
	"case_id": "0801",
	"case_query": "<short natural-language dispute description>"
}
```

Field descriptions:

| Field | Type | Description |
|---|---|---|
| case_id | string | Public identifier of the test case |
| case_query | string | Short natural-language description of the dispute and prediction question |

### Case Content Corpus
- Accessed through official API.
- Segmented case content; teams retrieve relevant segments per query.

### Law Corpus (example item shape)
```json
{
	"law_id": "901abc",
	"aid": 123,
	"content_article": "<article text>"
}
```

## Case Content API

### 1. Search Case Segments
Endpoint:

```http
POST /v1/case_segments/search
Authorization: Bearer <token>
Content-Type: application/json
```

Request example:
```json
{
	"case_id": "0001",
	"query": "hop dong chuyen nhuong quyen su dung dat ..."
}
```

Response example:
```json
{
	"case_id": "0001",
	"result": [
		{
			"hash_id": "hashsdjfvhlisduhtliudh",
			"text": "Ngay 04/5/2018 ..."
		}
	]
}
```

### 2. API Usage
- Multiple API calls are allowed.
- API call count can be used in analysis/tie-breaking.
- Excessive calls are penalized in evaluation (see formulas).

## Submission Details

### 1. Submission Format
File name:

```text
submission.json
```

Top-level: list of objects, one per test case.

Example:
```json
[
	{
		"case_id": "0891",
		"prediction": "A_WIN",
		"law_evidence": [
			{ "law_id": "47/2010/QH12", "aid": 270 },
			{ "law_id": "47/2010/QH12", "aid": 271 },
			{ "law_id": "91/2015/QH13", "aid": 357 }
		]
	}
]
```

Required fields:

| Field | Type | Required | Description |
|---|---|---|---|
| case_id | string | Yes | Public identifier of the test case |
| prediction | string | Yes | Outcome label |
| law_evidence | list[object] | Yes | Retrieved legal provisions |

Each item in law_evidence:

| Field | Type | Required | Description |
|---|---|---|---|
| law_id | string | Yes | Legal document identifier |
| aid | integer | Yes | Article/provision identifier |

Prediction labels explicitly required by submission/validation section:
- A_WIN
- B_WIN

## 2. Evaluation

### 2.1 Definitions
Let:
- V: number of test cases.
- m_i: total number of case-content segments for case i.
- c_i: number of Case Content API calls for case i.
- y_i: gold outcome label for case i.
- y_hat_i: predicted outcome label for case i.
- G_case_i: gold set of case evidence segments for case i.
- P_case_i: submitted set of case evidence segments for case i.
- G_law: all gold law evidence items over full test set.
- P_law: all submitted law evidence items over full test set.

### 2.2 Outcome Accuracy
Per case:

$$
Outcome_i =
\begin{cases}
1, & y\_hat\_i = y\_i \\
0, & \text{otherwise}
\end{cases}
$$

Overall:

$$
OutcomeAccuracy = \frac{1}{V}\sum\_{i=1}^{V} Outcome_i
$$

### 2.3 Case Evidence Recall
Per case:

$$
Recall\_{case,i} = \frac{|G\_{case,i} \cap P\_{case,i}|}{|G\_{case,i}|}
$$

### 2.4 API Efficiency Penalty
No-penalty budget:

$$
B_i = 2m_i
$$

Penalty starts when:

$$
c_i > 2m_i
$$

Recall component becomes zero when:

$$
c_i \ge 5m_i
$$

Efficiency factor:

$$
E_i =
\begin{cases}
1, & c_i \le 2m_i \\
1 - \frac{c_i - 2m_i}{3m_i}, & 2m_i < c_i < 5m_i \\
0, & c_i \ge 5m_i
\end{cases}
$$

Equivalent compact form:

$$
E_i = \max\left(0, 1 - \max\left(0, \frac{c_i - 2m_i}{3m_i}\right)\right)
$$

### 2.5 Penalized Case Evidence Recall
Per case:

$$
PenalizedRecall_i = Recall\_{case,i} \cdot E_i
$$

Overall:

$$
PenalizedCaseRecall = \frac{1}{V}\sum\_{i=1}^{V} PenalizedRecall_i
$$

### 2.6 Micro Law Evidence F1

$$
Precision\_{micro} = \frac{|G\_{law} \cap P\_{law}|}{|P\_{law}|}
$$

$$
Recall\_{micro} = \frac{|G\_{law} \cap P\_{law}|}{|G\_{law}|}
$$

$$
F1\_{micro} = \frac{2 \cdot Precision\_{micro} \cdot Recall\_{micro}}{Precision\_{micro} + Recall\_{micro}}
$$

### 2.7 Full Final Score Formula

$$
FinalScore = 0.70 \cdot OutcomeAccuracy + 0.20 \cdot PenalizedCaseRecall + 0.10 \cdot F1\_{micro}
$$

### 2.8 Example (from document pattern)
Given m_i = 20:
- 2m_i = 40
- 5m_i = 100

Selected API efficiency values:

| API calls c_i | E_i |
|---|---|
| 40 | 1.000 |
| 70 | 0.500 |
| 100 | 0.000 |

If Recall_case,i = 0.8:
- c_i = 40 -> PenalizedRecall_i = 0.8 * 1.000 = 0.800
- c_i = 70 -> PenalizedRecall_i = 0.8 * 0.500 = 0.400
- c_i = 100 -> PenalizedRecall_i = 0.8 * 0.000 = 0.000

## 3. Submission Validation
Validation conditions:
- Exactly one prediction per test case.
- case_id exists in official test set.
- No duplicate case_id.
- prediction is valid label.
- law_evidence items are valid.
- JSON parseable.

## Restriction

### 1. Reproducibility
Possible organizer checks:
- method report
- source code
- configs
- logs

### 2. Model / Data Limits
- Proprietary models are prohibited.
- Only open-weight models with fewer than 10B parameters.
- Externally annotated legal QA/entailment datasets are not allowed.

### 3. Submission Limits
- Maximum 3 submissions per day on leaderboard.
