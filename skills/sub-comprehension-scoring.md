---
name: speed-reading-active-recall-coach__sub-comprehension-scoring
description: Sub-skill of speed-reading-active-recall-coach — Score retention/comprehension via self-test performance against targets.
---

## Purpose
Design and implement a comprehension and retention scoring system based on self-test performance. This sub-skill provides measurable metrics to track reading effectiveness and validate improvement strategies.

## Inputs
- Structured intake record from `sub-reader-intake`
- Diagnostic scores from `sub-efficiency-diagnostic`
- Recall system design from `sub-recall-system`
- Self-test performance data (actual or projected)

## Core Frameworks Applied
1. **Testing effect (Roediger & Karpicke)**
   - Retrieval practice is the metric for learning
   - Test performance predicts long-term retention

2. **Metacognitive monitoring (Nelson & Narens)**
   - Calibration between confidence and accuracy
   - Judgment of learning accuracy

3. **Forgetting curve (Ebbinghaus)**
   - Time-dependent performance decay
   - Retention assessment intervals

## Scoring Metrics

### 1. Immediate Comprehension Score (ICS)
Measures understanding right after reading.

**Calculation:**
```python
def calculate_immediate_comprehension_score(test_results):
    """
    Calculate immediate comprehension score from post-reading test.

    test_results: {
        'questions_asked': int,
        'correct_answers': int,
        'partial_credit': int,  # Answers with some correctness
        'confidence_ratings': list of 1-5 ratings,
        'time_to_complete': minutes
    }
    """
    total_questions = test_results['questions_asked']
    correct = test_results['correct_answers']
    partial = test_results['partial_credit']

    # Weighted score: full credit = 1, partial = 0.5
    raw_score = (correct + 0.5 * partial) / total_questions

    # Time adjustment (comprehension shouldn't be too slow)
    expected_time = total_questions * 1.5  # 1.5 minutes per question
    actual_time = test_results['time_to_complete']

    if actual_time > expected_time * 2:
        time_penalty = 0.1  # 10% penalty for very slow responses
    else:
        time_penalty = 0

    # Confidence calibration
    confidence_ratings = test_results['confidence_ratings']
    avg_confidence = sum(confidence_ratings) / len(confidence_ratings) if confidence_ratings else 3

    # Calibration bonus: high confidence with accuracy = good metacognition
    accuracy = raw_score
    calibration = abs((avg_confidence / 5) - accuracy)

    if calibration < 0.1:  # Well-calibrated
        calibration_bonus = 0.05
    elif calibration < 0.2:  # Reasonably calibrated
        calibration_bonus = 0.02
    else:  # Poorly calibrated
        calibration_bonus = -0.05

    # Final score
    ics = max(0, min(100, (raw_score - time_penalty + calibration_bonus) * 100))

    return round(ics, 1)
```

### 2. Retention Score (RS)
Measures how well material is retained over time.

**Calculation:**
```python
def calculate_retention_score(test_history, target_retention_days, target_threshold):
    """
    Calculate retention score from delayed test performance.

    test_history: [
        {
            'day': 1,
            'questions_asked': 10,
            'correct_answers': 7,
            'target_threshold': 80
        },
        ...
    ]
    """
    scores = []

    for test in test_history:
        day = test['day']
        accuracy = test['correct_answers'] / test['questions_asked']

        # Weight by proximity to target retention day
        if day <= target_retention_days:
            time_weight = day / target_retention_days
        else:
            time_weight = 1.0

        # Calculate expected accuracy based on forgetting curve
        # Baseline: 50% at day 1, 20% at day 30 (without intervention)
        expected_baseline = max(20, 50 - (day * 1))

        # Improvement over baseline
        improvement = accuracy - (expected_baseline / 100)

        # Normalize against target
        target_score = (accuracy / (target_threshold / 100)) * 100

        # Apply time weight
        weighted_score = target_score * time_weight

        scores.append({
            'day': day,
            'raw_accuracy': accuracy,
            'baseline_expected': expected_baseline / 100,
            'improvement_over_baseline': improvement,
            'target_score': weighted_score
        })

    # Aggregate retention score
    if not scores:
        return 0, "No test data available"

    avg_score = sum(s['target_score'] for s in scores) / len(scores)

    # Decay penalty: score is most valid at target_retention_days
    closest_test = min(scores, key=lambda x: abs(x['day'] - target_retention_days))
    distance_penalty = abs(closest_test['day'] - target_retention_days) / target_retention_days

    final_rs = avg_score * (1 - distance_penalty * 0.2)

    return round(max(0, min(100, final_rs)), 1), scores
```

### 3. Comprehension Depth Score (CDS)
Measures depth of understanding beyond surface facts.

**Scoring by Question Type:**
```python
def calculate_comprehension_depth_score(question_performance):
    """
    Score comprehension based on question type performance.

    question_performance: {
        'factual': {correct: 8, total: 10},
        'conceptual': {correct: 6, total: 10},
        'application': {correct: 4, total: 10},
        'synthesis': {correct: 2, total: 10}
    }
    """
    # Weights by cognitive level (Bloom's taxonomy)
    weights = {
        'factual': 0.15,      # Remember
        'conceptual': 0.25,   # Understand
        'application': 0.30,  # Apply
        'synthesis': 0.30     # Analyze/Create
    }

    scores = {}

    for level, weight in weights.items():
        perf = question_performance.get(level, {'correct': 0, 'total': 1})
        if perf['total'] == 0:
            accuracy = 0
        else:
            accuracy = perf['correct'] / perf['total']

        scores[level] = {
            'accuracy': accuracy,
            'weighted_score': accuracy * weight * 100
        }

    # Total depth score
    total_cds = sum(s['weighted_score'] for s in scores.values())

    # Bonus for higher-order thinking performance
    higher_order_avg = (
        scores.get('application', {}).get('accuracy', 0) +
        scores.get('synthesis', {}).get('accuracy', 0)
    ) / 2

    if higher_order_avg > 0.7:
        depth_bonus = 5  # Strong higher-order performance
    elif higher_order_avg > 0.5:
        depth_bonus = 2
    else:
        depth_bonus = 0

    final_cds = min(100, total_cds + depth_bonus)

    return round(final_cds, 1), scores
```

### 4. Progress Velocity Score (PVS)
Measures rate of improvement over time.

**Calculation:**
```python
def calculate_progress_velocity_score(test_history, weeks_elapsed):
    """
    Calculate rate of improvement score.

    test_history: chronological list of test results
    weeks_elapsed: total time period
    """
    if len(test_history) < 2:
        return 0, "Insufficient data for velocity calculation"

    # Calculate trend
    first_test = test_history[0]
    last_test = test_history[-1]

    initial_accuracy = first_test['correct_answers'] / first_test['questions_asked']
    final_accuracy = last_test['correct_answers'] / last_test['questions_asked']

    # Absolute improvement
    improvement = final_accuracy - initial_accuracy

    # Expected improvement per research (10-15% with proper technique)
    expected_improvement_per_week = 0.03  # 3% per week

    # Velocity ratio
    actual_velocity = improvement / weeks_elapsed
    velocity_ratio = actual_velocity / expected_improvement_per_week

    # Score calculation
    if velocity_ratio >= 1.5:
        pvs = 100  # Excellent progress
        velocity_label = "Excellent"
    elif velocity_ratio >= 1.0:
        pvs = 85  # On track
        velocity_label = "On track"
    elif velocity_ratio >= 0.7:
        pvs = 70  # Adequate
        velocity_label = "Adequate"
    elif velocity_ratio >= 0.4:
        pvs = 50  # Below expected
        velocity_label = "Below expected"
    else:
        pvs = 30  # Stagnant or declining
        velocity_label = "Stagnant"

    # Add plateau detection
    recent_tests = test_history[-3:] if len(test_history) >= 3 else test_history
    recent_accuracies = [t['correct_answers'] / t['questions_asked'] for t in recent_tests]
    recent_variance = max(recent_accuracies) - min(recent_accuracies)

    if recent_variance < 0.05:
        plateau_detected = True
        pvs = min(pvs, 60)  # Cap score if plateaued
    else:
        plateau_detected = False

    return round(pvs, 1), {
        'velocity_ratio': round(velocity_ratio, 2),
        'velocity_label': velocity_label,
        'plateau_detected': plateau_detected,
        'im_per_week': round(improvement / weeks_elapsed, 3)
    }
```

### 5. Calibration Score (CS)
Measures metacognitive accuracy (how well you know what you know).

**Calculation:**
```python
def calculate_calibration_score(test_with_confidence):
    """
    Calculate metacognitive calibration score.

    test_with_confidence: [
        {
            'question': str,
            'answer': str,
            'is_correct': bool,
            'confidence': int  # 1-5 scale
        },
        ...
    ]
    """
    calibration_data = []

    for item in test_with_confidence:
        confidence = item['confidence']
        is_correct = item['is_correct']

        # Convert confidence to probability
        confidence_prob = confidence / 5

        # Calibration error: difference between confidence and correctness
        if is_correct:
            # Should have high confidence
            calibration_error = abs(confidence_prob - 1.0)
        else:
            # Should have low confidence
            calibration_error = abs(confidence_prob - 0.0)

        calibration_data.append({
            'confidence': confidence,
            'is_correct': is_correct,
            'calibration_error': calibration_error
        })

    # Average calibration error
    avg_error = sum(d['calibration_error'] for d in calibration_data) / len(calibration_data)

    # Convert error to score (lower error = higher score)
    cs = max(0, 100 - (avg_error * 100))

    # Overconfidence detection
    incorrect_high_conf = sum(1 for d in calibration_data
                             if not d['is_correct'] and d['confidence'] >= 4)
    total_incorrect = sum(1 for d in calibration_data if not d['is_correct'])

    overconfidence_ratio = incorrect_high_conf / total_incorrect if total_incorrect > 0 else 0

    if overconfidence_ratio > 0.5:
        cs -= 15  # Penalty for overconfidence
        calibration_issue = "Overconfident on incorrect answers"
    elif overconfidence_ratio > 0.3:
        cs -= 5
        calibration_issue = "Mild overconfidence detected"
    else:
        calibration_issue = "Well-calibrated"

    return round(max(0, cs), 1), {
        'avg_calibration_error': round(avg_error, 3),
        'overconfidence_ratio': round(overconfidence_ratio, 2),
        'calibration_issue': calibration_issue
    }
```

## Composite Comprehension Score

```python
def calculate_composite_comprehension(scores, intake_data):
    """
    Calculate weighted composite comprehension score.

    scores: {
        'immediate_comprehension': float,
        'retention': float,
        'comprehension_depth': float,
        'progress_velocity': float,
        'calibration': float
    }
    """
    # Weights depend on user goals
    primary_purpose = intake_data['context']['primary_purpose']

    weight_sets = {
        'exam_prep': {
            'immediate_comprehension': 0.15,
            'retention': 0.35,
            'comprehension_depth': 0.25,
            'progress_velocity': 0.15,
            'calibration': 0.10
        },
        'professional_development': {
            'immediate_comprehension': 0.20,
            'retention': 0.30,
            'comprehension_depth': 0.30,
            'progress_velocity': 0.10,
            'calibration': 0.10
        },
        'academic_research': {
            'immediate_comprehension': 0.15,
            'retention': 0.25,
            'comprehension_depth': 0.35,
            'progress_velocity': 0.15,
            'calibration': 0.10
        },
        'personal_growth': {
            'immediate_comprehension': 0.25,
            'retention': 0.30,
            'comprehension_depth': 0.25,
            'progress_velocity': 0.10,
            'calibration': 0.10
        }
    }

    weights = weight_sets.get(primary_purpose, weight_sets['exam_prep'])

    composite = sum(scores[key] * weights[key] for key in scores)

    # Confidence interval based on data quality
    data_completeness = sum(1 for s in scores.values() if s > 0) / len(scores)
    confidence = data_completeness

    return {
        'composite_score': round(composite, 1),
        'confidence': round(confidence, 2),
        'component_scores': scores,
        'weights_used': weights,
        'weights_rationale': get_weights_rationale(primary_purpose)
    }

def get_weights_rationale(purpose):
    rationales = {
        'exam_prep': "Higher weight on retention and depth for exam performance",
        'professional_development': "Balanced focus on immediate understanding and long-term application",
        'academic_research': "Emphasis on depth and synthesis for research work",
        'personal_growth': "Immediate comprehension weighted for enjoyment and ongoing interest"
    }
    return rationales.get(purpose, "Balanced weights for general learning")
```

## Test Design Templates

### Immediate Post-Reading Test
**Purpose:** Assess initial comprehension
**Duration:** 10-15 minutes
**Questions:** 8-12

```yaml
Template Structure:
  Section 1: Key Concepts (4-6 questions)
    - 2 Definition questions: "Define X in your own words"
    - 2 Explanation questions: "Explain why X happens"
    - 2 Connection questions: "How does X relate to Y"

  Section 2: Main Ideas (2-3 questions)
    - 1 Summary question: "What is the main argument of this reading?"
    - 1-2 Structure questions: "How does the author support their claim?"

  Section 3: Implications (2-3 questions)
    - 1 Application question: "How would this apply to [context]?"
    - 1-2 Extension questions: "What follows from this principle?"

Scoring:
  - Full credit: Complete and accurate answer
  - Partial credit: Incomplete but on right track
  - No credit: Incorrect or irrelevant answer
```

### Delayed Retention Test
**Purpose:** Assess retention over time
**Duration:** 15-20 minutes
**Questions:** 10-15

```yaml
Template Structure:
  Section 1: Free Recall (3 minutes)
    - "Write down everything you remember from the reading"
    - Score: Number of key concepts accurately recalled

  Section 2: Targeted Questions (7-12 questions)
    - Mix of factual, conceptual, application, and synthesis
    - Ratio based on material type and goals

  Section 3: Confidence Rating (each question)
    - 1-5 scale: How confident are you in this answer?
    - Used for calibration score

Scoring:
  - Accuracy compared to target threshold
  - Calibration compared to confidence ratings
  - Depth bonus for higher-order question performance
```

## Output Structure

```json
{
  "comprehension_score_id": "uuid",
  "timestamp": "2026-07-02T10:00:00Z",
  "intake_id": "reference",
  "diagnostic_id": "reference",

  "test_summary": {
    "tests_completed": 5,
    "test_dates": ["2026-06-01", "2026-06-03", "2026-06-07", "2026-06-14", "2026-06-30"],
    "total_questions_asked": 52,
    "overall_accuracy": 0.73,
    "weeks_elapsed": 4
  },

  "dimension_scores": {
    "immediate_comprehension": {
      "score": 78.5,
      "max_points": 100,
      "most_recent": 82,
      "trend": "improving",
      "evidence_base": ["Testing effect research"],
      "interpretation": "Strong initial understanding of material"
    },
    "retention": {
      "score": 71.2,
      "max_points": 100,
      "target_threshold": 80,
      "target_met": false,
      "gap": 8.8,
      "evidence_base": ["Ebbinghaus forgetting curve", "Cepeda 2008"],
      "interpretation": "Below target but showing improvement over baseline"
    },
    "comprehension_depth": {
      "score": 68.0,
      "max_points": 100,
      "by_level": {
        "factual": {"accuracy": 0.85, "weighted_score": 12.75},
        "conceptual": {"accuracy": 0.72, "weighted_score": 18.0},
        "application": {"accuracy": 0.60, "weighted_score": 18.0},
        "synthesis": {"accuracy": 0.48, "weighted_score": 14.4}
      },
      "depth_bonus": 5,
      "evidence_base": ["Bloom's taxonomy", "Anderson & Krathwohl 2001"],
      "interpretation": "Strong factual recall, developing higher-order skills"
    },
    "progress_velocity": {
      "score": 85.0,
      "max_points": 100,
      "velocity_ratio": 1.1,
      "velocity_label": "On track",
      "improvement_per_week": 0.033,
      "plateau_detected": false,
      "evidence_base": ["Learning curve research"],
      "interpretation": "Improving at expected rate with current strategies"
    },
    "calibration": {
      "score": 72.0,
      "max_points": 100,
      "avg_calibration_error": 0.28,
      "overconfidence_ratio": 0.33,
      "calibration_issue": "Mild overconfidence detected",
      "evidence_base": ["Nelson & Narens metacognition research"],
      "interpretation": "Generally aware of knowledge but somewhat overconfident"
    }
  },

  "composite_score": {
    "score": 74.3,
    "confidence": 0.80,
    "target": 80,
    "gap_to_target": 5.7,
    "on_track": true,
    "weights_used": {
      "immediate_comprehension": 0.15,
      "retention": 0.35,
      "comprehension_depth": 0.25,
      "progress_velocity": 0.15,
      "calibration": 0.10
    },
    "weights_rationale": "Higher weight on retention and depth for exam performance"
  },

  "recommendations": [
    {
      "dimension": "comprehension_depth",
      "finding": "Application and synthesis scores below factual recall",
      "recommendation": "Practice more application and synthesis questions",
      "expected_impact": "+8-12 points on depth score",
      "implementation": "Add 2 application questions per reading session"
    },
    {
      "dimension": "calibration",
      "finding": "Mild overconfidence on incorrect answers",
      "recommendation": "Practice confidence-rating before answering",
      "expected_impact": "+5-8 points on calibration score",
      "implementation": "Rate confidence 1-5, then check accuracy"
    },
    {
      "dimension": "retention",
      "finding": "8.8 points below target",
      "recommendation": "Increase review frequency from current schedule",
      "expected_impact": "+10-15 points on retention score",
      "implementation": "Add day-2 and day-5 review sessions"
    }
  ],

  "next_test_plan": {
    "scheduled_date": "2026-07-07",
    "test_type": "delayed_retention",
    "focus_areas": ["application", "synthesis"],
    "estimated_duration_minutes": 20,
    "question_count": 15
  }
}
```

## Outputs
- Detailed comprehension scores across all dimensions
- Evidence citations for scoring methods
- Trend analysis over time
- Calibration assessment
- Specific recommendations for improvement
- Next test plan with focus areas

## Quality Gate
- [ ] All scores calculated using defined algorithms
- [ ] Evidence citations provided for each metric
- [ ] Weights disclosed and rationale explained
- [ ] Confidence intervals calculated
- [ ] Recommendations tied to score findings
- [ ] Target comparison included
- [ ] Next test plan specified

## Error Handling

If test data is insufficient:
```json
{
  "score": 0,
  "status": "insufficient_data",
  "message": "Comprehension scoring requires at least 2 test sessions over time",
  "minimum_requirement": "2 tests spaced at least 3 days apart",
  "current_data": "1 test session completed",
  "recommendation": "Complete next scheduled test on [date] to enable scoring"
}
```

If test quality is poor:
```json
{
  "score": 45,
  "status": "low_confidence",
  "message": "Test quality issues detected",
  "issues": [
    "Questions were primarily factual (lower cognitive demand)",
    "No confidence ratings provided (cannot assess calibration)",
    "Time between tests insufficient for retention assessment"
  ],
  "recommendations": [
    "Include higher-order questions in next test",
    "Add confidence ratings for calibration assessment",
    "Maintain minimum 7-day interval for retention tests"
  ]
}
```
