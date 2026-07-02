---
name: speed-reading-active-recall-coach__sub-efficiency-diagnostic
description: Sub-skill of speed-reading-active-recall-coach — Diagnose realistic speed gains (skimming/previewing) vs comprehension trade-offs and debunk myths.
---

## Purpose
Apply evidence-based diagnostics to assess reading efficiency, identify realistic improvement potential, and debunk common speed-reading myths. This sub-skill scores current reading patterns against cognitive science research.

## Inputs
- Structured intake record from `sub-reader-intake`
- Relevant entries from `SECOND-KNOWLEDGE-BRAIN.md`
- Live research via WebSearch/WebFetch (optional, for trend-sensitive facts)

## Scoring Dimensions

### 1. Reading Efficiency (Realistic) - 0-100 points
Assesses current reading speed against realistic baselines and identifies genuine improvement potential.

**Scoring Algorithm:**
```python
def score_reading_efficiency(intake_data):
    current_wpm = intake_data['profile']['current_wpm']
    target_wpm = intake_data['goals'].get('target_wpm', current_wpm * 1.5)
    material_type = intake_data['profile']['material_type']

    # Baseline from research
    baselines = {
        'narrative': 250,      # Average for fiction/general
        'technical': 150,       # Slower for dense technical
        'professional': 200,   # Business/industry
        'academic': 180,       # Journal articles
        'news': 275,           # Articles/briefings
        'reference': 120       # Lookup/manuals
    }

    expected_baseline = baselines.get(material_type, 200)

    # Score calculation
    baseline_ratio = current_wpm / expected_baseline

    # Points for being at or above baseline
    if baseline_ratio >= 1.0:
        efficiency_score = min(100, 70 + (baseline_ratio - 1.0) * 30)
    else:
        efficiency_score = 70 * baseline_ratio

    # Realistic gain ceiling from research
    realistic_gain_factor = 1.3  # 30% improvement max with retained comprehension
    realistic_max = current_wpm * realistic_gain_factor

    # Myth-busting penalty for unrealistic targets
    if target_wpm > realistic_max:
        efficiency_score -= 20  # Penalty for unrealistic expectations
        warnings.append(f"Target {target_wpm} wpm exceeds evidence-based ceiling of {realistic_max:.0f} wpm")

    return round(efficiency_score), warnings
```

**Evidence Base:**
- **Rayner et al. (2016)**: Subvocalization limits comprehension to ~300-400 wpm
- **Carver (1992)**: Rauding speed (natural reading) typically 200-300 wpm
- **Just & Carpenter (1987)**: Eye-movement research shows fixation duration limits

### 2. Comprehension Accuracy - 0-100 points
Evaluates current comprehension levels and identifies improvement strategies.

**Scoring Algorithm:**
```python
def score_comprehension_accuracy(intake_data):
    comprehension_rate = intake_data['profile']['comprehension_rate']
    target_comprehension = intake_data['goals']['target_comprehension']
    material_density = intake_data['profile']['material_density']

    # Density penalty factor
    density_factors = {
        'low': 1.0,
        'medium': 0.9,
        'high': 0.75
    }

    density_penalty = density_factors.get(material_density, 0.85)

    # Base score from current comprehension
    base_score = comprehension_rate * density_penalty

    # Strategy effectiveness modifiers
    current_strategies = intake_data['context'].get('current_strategies', [])
    strategy_effects = {
        'rereading': 0,        # Low utility per Dunlosky
        'highlighting': 0,     # Low utility per Dunlosky
        'summarization': 10,   # Moderate utility
        'self_testing': 20,     # High utility
        'elaboration': 15,     # Moderate-high utility
        'mnemonics': 12        # Moderate utility
    }

    strategy_bonus = sum(strategy_effects.get(s, 5) for s in current_strategies)

    # No-penalty for not using strategies (can learn them)
    if not current_strategies:
        strategy_bonus = 0

    # Gap to target
    gap = target_comprehension - comprehension_rate

    # Realistic improvement per research (10-15 points with proper technique)
    if gap > 15:
        warnings.append(f"Comprehension gain of {gap}% exceeds typical improvement (10-15%)")

    final_score = min(100, base_score + strategy_bonus)

    return round(final_score), warnings
```

**Evidence Base:**
- **Dunlosky et al. (2013)**: Rereading and highlighting have low utility; retrieval practice has high utility
- **McNamara et al. (2004)**: Reading strategy instruction improves comprehension 10-15%
- **Kintsch (1998)**: Construction-integration model shows comprehension depends on working memory and prior knowledge

### 3. Retention Durability - 0-100 points
Assesses current retention patterns and evidence-based improvement potential.

**Scoring Algorithm:**
```python
def score_retention_durability(intake_data):
    retention_days = intake_data['goals']['retention_days']
    retention_threshold = intake_data['goals']['retention_threshold']
    current_strategies = intake_data['context'].get('current_strategies', [])

    # Baseline forgetting curve (Ebbinghaus)
    # Without rehearsal: ~50% after 1 day, ~20% after 30 days
    forgetting_curve = {
        1: 50,
        7: 30,
        14: 25,
        30: 20,
        60: 15,
        90: 10
    }

    baseline_retention = forgetting_curve.get(retention_days, 15)

    # Strategy effectiveness for retention
    retention_strategy_effects = {
        'rereading': 5,        # Small benefit
        'highlighting': 3,     # Minimal benefit
        'spaced_repetition': 35,  # Major benefit
        'self_testing': 30,    # Major benefit
        'interleaving': 20,    # Moderate-high benefit
        'elaboration': 18      # Moderate benefit
    }

    strategy_bonus = sum(retention_strategy_effects.get(s, 0) for s in current_strategies)

    # Unrealistic threshold check
    required_improvement = retention_threshold - baseline_retention

    if required_improvement > 50:
        warnings.append(f"Retention target {retention_threshold}% at {retention_days} days requires spaced practice; current strategies insufficient")

    # Score calculation
    potential_improvement = min(50, strategy_bonus)
    projected_retention = baseline_retention + potential_improvement

    score = (projected_retention / retention_threshold) * 100

    return min(100, round(score)), warnings
```

**Evidence Base:**
- **Ebbinghaus (1885)**: Forgetting curve baseline
- **Cepeda et al. (2008)**: Spaced repetition significantly improves retention
- **Roediger & Karpicke (2006)**: Retrieval practice outperforms rereading
- **Kelley & Whatson (2013)**: Spaced practice in real educational settings shows 10%+ gains

### 4. Myth-Resistance - 0-100 points
Evaluates susceptibility to common speed-reading myths and misconceptions.

**Myth Detection Scoring:**
```python
def score_myth_resistance(intake_data):
    score = 100  # Start perfect, deduct for myth indicators
    myths_detected = []

    current_wpm = intake_data['profile']['current_wpm']
    target_wpm = intake_data['goals'].get('target_wpm', current_wpm)
    comprehension_rate = intake_data['profile']['comprehension_rate']

    # Myth 1: Speed without comprehension tradeoff
    if current_wpm > 400 and comprehension_rate > 80:
        score -= 30
        myths_detected.append("claims high speed with high comprehension beyond research ceiling")

    if target_wpm > 600:
        score -= 25
        myths_detected.append("target speed exceeds physiological limits (subvocalization)")

    # Myth 2: Quick fixes possible
    time_constraint = intake_data['goals'].get('time_constraint_weeks')
    if time_constraint and time_constraint < 4:
        score -= 20
        myths_detected.append("expects significant improvement in under 4 weeks")

    # Myth 3: One technique works for everything
    if intake_data['context'].get('pain_points', []) == ['slow_reading_speed']:
        score -= 15
        myths_detected.append("focuses only on speed, ignoring comprehension/retention")

    # Myth 4: Highlighting/rereading are effective
    strategies = intake_data['context'].get('current_strategies', [])
    if set(strategies).issubset(['rereading', 'highlighting']):
        score -= 20
        myths_detected.append("relies on low-utility strategies per Dunlosky et al.")

    # Myth 5: Speed reading works for all material types
    if intake_data['profile']['material_type'] == 'technical' and target_wpm > 300:
        score -= 20
        myths_detected.append("expects high speed on dense technical material")

    return max(0, round(score)), myths_detected
```

**Common Myths Addressed:**
1. **"Read 1000+ wpm with full comprehension"**
   - Evidence: Rayner et al. (2016) - subvocalization limits to ~300-400 wpm
   - Reality: Skimming exists but is different from comprehension reading

2. **"Eliminate subvocalization to read faster"**
   - Evidence: Slow reading without inner speech shows comprehension drops
   - Reality: Subvocalization supports semantic processing

3. **"Highlighting helps me remember"**
   - Evidence: Dunlosky et al. (2013) - low utility for learning
   - Reality: Active recall required, not passive marking

4. **"Rereading is the best way to learn"**
   - Evidence: Roediger & Karpicke (2006) - retrieval practice superior
   - Reality: Rereading creates fluency illusion without retention

5. **"Speed reading works for everything"**
   - Evidence: Different strategies for different material types
   - Reality: Preview/skim for structure, slow read for dense content

### 5. Current Strategy Effectiveness - 0-100 points
Evaluates how well current reading/study strategies align with evidence.

**Scoring Algorithm:**
```python
def score_strategy_effectiveness(intake_data):
    current_strategies = intake_data['context'].get('current_strategies', [])
    pain_points = intake_data['context'].get('pain_points', [])

    # Evidence-based strategy ratings (Dunlosky et al. 2013)
    strategy_utilities = {
        # High utility
        'self_testing': 5,
        'spaced_repetition': 5,
        'elaboration': 4,
        'interleaving': 4,

        # Moderate utility
        'summarization': 3,
        'mnemonics': 3,
        'keyword': 2,

        # Low utility
        'rereading': 1,
        'highlighting': 1,
        'underlining': 1
    }

    if not current_strategies:
        return 50, ["no current strategies identified - neutral baseline"]

    # Calculate average utility
    total_utility = sum(strategy_utilities.get(s, 2) for s in current_strategies)
    avg_utility = total_utility / len(current_strategies)

    # Normalize to 100-point scale
    normalized_score = (avg_utility / 5) * 100

    # Strategy-pain alignment check
    recommendations = []
    if 'forgetting_content' in pain_points and 'spaced_repetition' not in current_strategies:
        recommendations.append("Add spaced repetition for forgetting issues")
    if 'poor_comprehension' in pain_points and 'self_testing' not in current_strategies:
        recommendations.append("Add self-testing to verify comprehension")
    if 'difficulty_applying' in pain_points and 'elaboration' not in current_strategies:
        recommendations.append("Add elaboration techniques for application")

    return round(normalized_score), recommendations
```

## Composite Score Calculation

```python
def calculate_composite_score(scores):
    """
    Weighted composite score from all dimensions.
    Weights disclosed and evidence-justified.
    """
    weights = {
        'reading_efficiency': 0.20,      # Important but not sole focus
        'comprehension_accuracy': 0.25,   # Primary goal
        'retention_durability': 0.25,    # Primary goal
        'myth_resistance': 0.15,         # Guard against false promises
        'strategy_effectiveness': 0.15    # Practical implementation
    }

    composite = sum(scores[key] * weights[key] for key in scores)

    # Confidence interval based on consistency across dimensions
    score_values = list(scores.values())
    variance = max(score_values) - min(score_values)
    confidence = max(0.5, 1.0 - (variance / 100))

    return {
        'composite_score': round(composite, 1),
        'confidence': round(confidence, 2),
        'component_scores': scores,
        'weights_explained': weights
    }
```

## Diagnostic Output Structure

```json
{
  "diagnostic_id": "uuid",
  "timestamp": "2026-07-02T10:00:00Z",
  "intake_id": "reference_to_intake",

  "dimension_scores": {
    "reading_efficiency": {
      "score": 65,
      "max_points": 100,
      "evidence_base": ["Rayner et al. 2016", "Carver 1992"],
      "findings": [
        "Current wpm (250) at baseline for technical material",
        "Target (400 wpm) within realistic 30% improvement ceiling",
        "No comprehension tradeoff expected with proper technique"
      ],
      "warnings": []
    },
    "comprehension_accuracy": {
      "score": 72,
      "max_points": 100,
      "evidence_base": ["Dunlosky et al. 2013", "McNamara 2004"],
      "findings": [
        "Current comprehension (70%) typical for technical material",
        "Gap to target (85%) within achievable 10-15% improvement",
        "Current strategies (rereading, highlighting) show low utility"
      ],
      "warnings": [
        "Replace rereading/highlighting with self-testing for 15-20% improvement"
      ]
    },
    "retention_durability": {
      "score": 58,
      "max_points": 100,
      "evidence_base": ["Ebbinghaus 1885", "Cepeda 2008", "Roediger 2006"],
      "findings": [
        "Baseline retention at 30 days: ~20% (forgetting curve)",
        "Current strategies provide minimal retention benefit",
        "Spaced repetition could improve to 55-60% retention"
      ],
      "warnings": [
        "Retention target (80%) requires spaced practice implementation",
        "Current strategies insufficient for long-term retention goals"
      ]
    },
    "myth_resistance": {
      "score": 85,
      "max_points": 100,
      "evidence_base": ["Rayner 2016", "Dunlosky 2013"],
      "findings": [
        "No major misconceptions detected",
        "Targets are realistic and evidence-based",
        "Good awareness of comprehension-speed tradeoff"
      ],
      "myths_detected": [],
      "warnings": []
    },
    "strategy_effectiveness": {
      "score": 30,
      "max_points": 100,
      "evidence_base": ["Dunlosky et al. 2013"],
      "findings": [
        "Current strategies: rereading (low utility), highlighting (low utility)",
        "Average utility: 1.0/5.0 (20%)"
      ],
      "recommendations": [
        "Replace rereading with self-testing for retrieval practice",
        "Replace highlighting with elaboration for deeper encoding",
        "Add spaced repetition for retention improvements"
      ],
      "warnings": []
    }
  },

  "composite_score": {
    "score": 62.0,
    "confidence": 0.73,
    "weights_explained": {
      "reading_efficiency": 0.20,
      "comprehension_accuracy": 0.25,
      "retention_durability": 0.25,
      "myth_resistance": 0.15,
      "strategy_effectiveness": 0.15
    }
  },

  "priority_improvements": [
    {
      "dimension": "strategy_effectiveness",
      "impact": "high",
      "effort": "medium",
      "recommendation": "Implement spaced repetition system for 30-40% retention gain"
    },
    {
      "dimension": "comprehension_accuracy",
      "impact": "medium",
      "effort": "low",
      "recommendation": "Add self-testing after each reading session"
    },
    {
      "dimension": "retention_durability",
      "impact": "high",
      "effort": "medium",
      "recommendation": "Implement expanding-interval review schedule"
    }
  ]
}
```

## Outputs
- Detailed diagnostic report with dimension scores
- Evidence citations for each finding
- Warnings for unrealistic expectations
- Myths detected and corrected
- Priority improvement recommendations ranked by impact × effort

## Quality Gate
- [ ] All dimensions scored against named frameworks
- [ ] Each score includes evidence citation
- [ ] Unrealistic expectations flagged with corrective information
- [ ] Myths detected and corrected with research
- [ ] Composite score weights disclosed
- [ ] Confidence interval calculated and disclosed
- [ ] No recommendations made without evidence backing

## Error Handling
If evidence is insufficient:
1. State limitation explicitly
2. Provide best available proxy evidence
3. Mark as assumption rather than finding
4. Recommend validation through self-testing

Example:
```
Assumption: Your retention with current strategies is estimated at 30%
based on Ebbinghaus forgetting curve. Individual retention varies
significantly based on material, prior knowledge, and cognitive factors.

Recommendation: Measure actual retention through self-testing in
1 week to calibrate to your personal baseline.
```
