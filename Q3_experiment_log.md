# Q3 ESG LLM Triage Experiment Log
## BUS5001 Assessment 3 — Cloud Platforms and Analytics
## Student: Thao Mai Linh Nguyen | ID: 22359204

## Model Used
- LLM: Claude Sonnet (claude.ai) with improved prompt template
- Baseline: facebook/bart-large-mnli via HuggingFace (Google Colab)

## Prompt Template (Improved)
You are an ESG Operations Triage Analyst working for a large
organisation...
[full prompt as used in experiment]

## Test Messages
1. "There is a water leak in Building C that has been running all morning."
2. "The recycling bins are contaminated again and no one seems to be checking them."
3. "The accessible entrance near the main building has been blocked for two days."

## LLM Results (Claude)
### Message 1
```json
{
  "issue_category": "WATER",
  "urgency": "HIGH",
  "sentiment": "NEGATIVE",
  "followup_required": "Y",
  "recommended_team": "Facilities Management",
  "escalation_reason": "Ongoing water leak reported for an extended period",
  "data_sensitivity_risk": "LOW",
  "brief_summary": "A water leak in Building C has been running all morning."
}
```
### Message 2
```json
{
  "issue_category": "WASTE",
  "urgency": "MEDIUM",
  "sentiment": "NEGATIVE",
  "followup_required": "Y",
  "recommended_team": "Waste Management Team",
  "escalation_reason": "Recurring contamination suggests systemic oversight issue",
  "data_sensitivity_risk": "LOW",
  "brief_summary": "Recycling bins repeatedly contaminated with no corrective action."
}
```
### Message 3
```json
{
  "issue_category": "ACCESSIBILITY",
  "urgency": "HIGH",
  "sentiment": "NEGATIVE",
  "followup_required": "Y",
  "recommended_team": "Facilities Management",
  "escalation_reason": "Blocked accessible entrance may violate disability compliance",
  "data_sensitivity_risk": "LOW",
  "brief_summary": "Accessible entrance blocked for two consecutive days."
}
```

## HuggingFace Baseline Results (facebook/bart-large-mnli)
| Message | Top Label | Score |
|---|---|---|
| Water leak | water | 74.9% |
| Recycling bins | facilities | 60.3% |
| Blocked entrance | accessibility | 79.6% |

## Comparison Summary
| Message | LLM Category | HuggingFace Category | Agreement |
|---|---|---|---|
| Water leak | WATER | water | YES |
| Recycling bins | WASTE | facilities | NO |
| Blocked entrance | ACCESSIBILITY | accessibility | YES |
