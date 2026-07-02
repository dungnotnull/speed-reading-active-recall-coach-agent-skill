---
name: speed-reading-active-recall-coach__sub-reader-intake
description: Sub-skill of speed-reading-active-recall-coach — Capture current reading speed, comprehension goals, material type, available time and retention targets.
---

## Purpose
Capture and validate all required inputs for reading efficiency and retention coaching through structured intake. This sub-skill ensures complete, normalized data collection before analysis begins.

## Required Input Fields

### Core Reading Profile
| Field | Type | Required | Validation | Example |
|-------|------|----------|------------|---------|
| `current_wpm` | number | Yes | Positive integer, 50-1000 | 250 |
| `comprehension_rate` | number | Yes | 0-100 percentage | 70 |
| `material_type` | enum | Yes | See categories below | technical |
| `material_density` | enum | Yes | low, medium, high | high |
| `daily_reading_minutes` | number | Yes | Positive integer | 30 |

### Goals & Constraints
| Field | Type | Required | Validation | Example |
|-------|------|----------|------------|---------|
| `target_wpm` | number | No | Positive integer | 400 |
| `target_comprehension` | number | Yes | 0-100 percentage | 85 |
| `retention_days` | number | Yes | Positive integer | 30 |
| `retention_threshold` | number | Yes | 0-100 percentage | 80 |
| `time_constraint_weeks` | number | No | Positive integer, null if none | 8 |

### Context
| Field | Type | Required | Validation | Example |
|-------|------|----------|------------|---------|
| `primary_purpose` | enum | Yes | See purposes below | exam_prep |
| `current_strategies` | array | No | List of strings | ["rereading", "highlighting"] |
| `pain_points` | array | Yes | At least one required | See points below |
| `previous_training` | boolean | No | true/false | false |

### Material Types (enum values)
- `narrative`: Fiction, biographies, general non-fiction
- `technical`: Textbooks, research papers, technical documentation
- `professional`: Business books, industry publications
- `academic`: Journal articles, course materials
- `news`: Articles, reports, briefings
- `reference`: Manuals, encyclopedias, lookup materials

### Primary Purposes (enum values)
- `exam_prep`: Preparing for standardized or course exams
- `professional_development`: Work-related skill advancement
- `academic_research`: Literature review, dissertation work
- `personal_growth`: Self-help, philosophy, general learning
- `information_maintenance`: Staying current in field
- `pleasure`: Recreational reading with improvement goals

### Pain Points (select at least one, can specify multiple)
- `forgetting_content`: Unable to recall material after time passes
- `slow_reading_speed`: Reading pace feels inadequate for workload
- `poor_comprehension`: Understanding suffers, especially with dense text
- `difficulty_focusing`: Mind wanders, frequent re-reading needed
- `overwhelmed_by_volume`: Too much material, not enough time
- `inefficient_note_taking`: Notes don't aid recall or understanding
- `test_anxiety`: Know material but freeze during assessments
- `difficulty_applying`: Can read but struggle to use knowledge

## Procedure

### Step 1: Missing Input Detection
Ask targeted questions for any missing required fields. Group related questions to minimize back-and-forth.

**Question Templates:**
```
[IF current_wpm missing]:
  "What's your current reading speed in words per minute? If unsure, you can estimate:
   - 150-200 wpm: Average untrained reader
   - 200-300 wpm: College-educated reader
   - 300-400 wpm: Above-average reader
   - 400+ wpm: Very fast reader"

[IF comprehension_rate missing]:
  "What's your typical comprehension rate as a percentage?
   Consider: If you read a chapter and were immediately tested,
   what score would you expect?"

[IF material_type missing]:
  "What type of material do you primarily want to improve with?
   Options: narrative, technical, professional, academic, news, reference"

[IF retention_days missing]:
  "How long do you need to remember the material? (in days)
   - 7 days: Short-term retention (e.g., weekly quiz)
   - 30 days: Medium-term (e.g., monthly exam)
   - 90+ days: Long-term (e.g., semester, certification)"

[IF pain_points missing]:
  "What are your main challenges with reading and retention?
   Select all that apply: forgetting_content, slow_reading_speed,
   poor_comprehension, difficulty_focusing, overwhelmed_by_volume,
   inefficient_note_taking, test_anxiety, difficulty_applying"
```

### Step 2: Validate and Normalize
Apply validation rules and flag inconsistencies:

**Validation Rules:**
```python
# Pseudo-code for validation
def validate_intake(data):
    errors = []

    # Range checks
    if data['current_wpm'] < 50 or data['current_wpm'] > 1000:
        errors.append("current_wpm outside realistic bounds (50-1000)")

    if data['comprehension_rate'] < 0 or data['comprehension_rate'] > 100:
        errors.append("comprehension_rate must be 0-100")

    if data['target_comprehension'] < data['comprehension_rate']:
        warnings.append("target_comprehension below current - may indicate estimation error")

    # Consistency checks
    if data['target_wpm'] and data['target_wpm'] < data['current_wpm']:
        warnings.append("target_wpm below current_wpm - confirm intentional")

    # Time feasibility
    if data['time_constraint_weeks']:
        estimated_weeks_for_improvement = estimate_improvement_time(data)
        if estimated_weeks_for_improvement > data['time_constraint_weeks'] * 1.5:
            warnings.append(f"ambitious goal for {data['time_constraint_weeks']}-week constraint")

    return errors, warnings
```

**Red Flags that require explicit acknowledgment:**
- `current_wpm` > 600 with `comprehension_rate` > 80% → Likely overestimation; cite subvocalization research
- `retention_days` < 7 with `retention_threshold` > 90% → Unrealistic without spaced practice
- `daily_reading_minutes` < 15 with significant improvement goals → Insufficient dosage
- Claim of previous training without measurable improvement → Training may have been ineffective

### Step 3: Framework Mapping
Map validated inputs to relevant evaluation frameworks:

```yaml
Framework Mapping:
  Retrieval practice (Roediger):
    - Uses: retention_days, retention_threshold, pain_points.forgetting_content
    - Evidence base: Testing effect superior to rereading for long-term retention

  Spaced repetition (Ebbinghaus/SuperMemo):
    - Uses: retention_days, daily_reading_minutes, time_constraint_weeks
    - Evidence base: Expanding intervals defeat forgetting curve

  Cognitive load theory (Sweller):
    - Uses: material_density, material_type, comprehension_rate
    - Evidence base: Working memory limits affect processing of dense material

  Reading-efficiency research:
    - Uses: current_wpm, target_wpm, material_type
    - Evidence base: RSVP/subvocalization limits (~300-400 wpm ceiling with comprehension)

  Feynman technique:
    - Uses: primary_purpose, pain_points.difficulty_applying
    - Evidence base: Self-explanation deepens encoding
```

### Step 4: Structure Output
Produce JSON-like structured record for downstream stages:

```json
{
  "intake_id": "uuid",
  "timestamp": "2026-07-02T10:00:00Z",
  "validated": true,
  "warnings": ["target_wpm below current_wpm - confirm intentional"],
  "profile": {
    "current_wpm": 250,
    "comprehension_rate": 70,
    "material_type": "technical",
    "material_density": "high",
    "daily_reading_minutes": 30
  },
  "goals": {
    "target_wpm": 400,
    "target_comprehension": 85,
    "retention_days": 30,
    "retention_threshold": 80,
    "time_constraint_weeks": 8
  },
  "context": {
    "primary_purpose": "exam_prep",
    "current_strategies": ["rereading", "highlighting"],
    "pain_points": ["forgetting_content", "difficulty_focusing"],
    "previous_training": false
  },
  "framework_relevance": {
    "retrieval_practice": "high",
    "spaced_repetition": "high",
    "cognitive_load": "medium",
    "reading_efficiency": "high",
    "feynman_technique": "medium"
  }
}
```

## Evidence-Based Validation Rules

**Source: Rayner et al. (2016). "So much to read, so little time: How do we read?" Psychological Science in the Public Interest.**
- Subvocalization limits comprehension to ~300-400 wpm max
- RSVP methods show speed-comprehension tradeoff above this threshold
- Validation: Flag `current_wpm` > 400 with comprehension > 80%

**Source: Dunlosky et al. (2013). "Improving Students' Learning With Effective Learning Techniques." Psychological Science.**
- Rereading and highlighting show low utility
- Retrieval practice shows high utility
- Validation: Flag ineffective strategies in `current_strategies`, suggest alternatives

**Source: Ebbinghaus (1885) + modern replication (Cepeda et al., 2008)**
- Forgetting curve shows ~50% retention after 1 day without rehearsal
- Spaced intervals improve retention significantly
- Validation: Flag unrealistic retention targets without practice schedule

## Outputs
- Structured intake record (JSON format)
- Validation summary with any warnings
- Framework relevance scores
- Red flag notifications if present

## Quality Gate
- [ ] All required fields collected
- [ ] Validation passed (errors resolved)
- [ ] Inconsistencies flagged and either resolved or acknowledged
- [ ] Framework relevance determined for scoring stage
- [ ] No assumptions made about missing data

## Error Handling
If validation fails:
1. List specific fields needing correction
2. Explain why the value is problematic
3. Suggest realistic alternatives based on research
4. Request explicit confirmation for unusual but intentional choices

Example error message:
```
Validation Issue: current_wpm = 800 with comprehension_rate = 90%

Research evidence (Rayner et al., 2016) indicates subvocalization limits
comprehension to approximately 300-400 words per minute. Speeds above
this threshold show significant comprehension tradeoffs.

Options:
1. If this is your honest estimate, we will proceed but scores will reflect
   the evidence-based likelihood of overestimation.
2. If you're unsure, consider measuring with a speed test or provide a
   more conservative estimate.
3. If referring to skimming speed only, we can adjust expectations to
   reflect that scanning differs from full comprehension reading.

Please confirm your choice or provide an updated value.
```
