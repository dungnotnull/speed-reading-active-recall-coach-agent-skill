# CLUSTER-INTEGRATION.md — Career, Learning & Skills Cluster

Documentation for shared sub-skill interfaces and reusable components across the `career-education` skill cluster.

## Cluster Overview

The **Career, Learning & Skills** cluster contains skills focused on evidence-based personal development, learning optimization, and skill acquisition.

**Current Skills:**
1. `speed-reading-active-recall-coach` (Idea #197) — Reading efficiency and retention
2. [Placeholder for other cluster members]

**Shared Domain:**
- Learning science and cognitive psychology
- Evidence-based improvement strategies
- Measurement and tracking systems
- Habit formation and implementation

## Shared Sub-Skill Interfaces

### Intake Interface Pattern

All cluster skills use a consistent intake pattern for data collection:

```yaml
Shared Intake Structure:
  core_profile:
    current_baseline: number
    target_goal: number
    primary_domain: enum
    constraint_context: object

  goals_and_constraints:
    target_threshold: number
    time_horizon: number
    resource_constraints: object

  context:
    primary_purpose: enum
    current_approaches: array
    pain_points: array
    background_factors: object
```

**Implementation in speed-reading-active-recall-coach:**
```python
intake_schema = {
    'core_profile': {
        'current_wpm': 'current_baseline',
        'target_wpm': 'target_goal',
        'material_type': 'primary_domain'
    },
    'goals_and_constraints': {
        'retention_threshold': 'target_threshold',
        'retention_days': 'time_horizon',
        'daily_reading_minutes': 'resource_constraints'
    },
    'context': {
        'primary_purpose': 'primary_purpose',
        'current_strategies': 'current_approaches',
        'pain_points': 'pain_points'
    }
}
```

**Reuse Pattern:**
Other cluster skills should:
1. Adopt this structure for their domain
2. Map domain-specific fields to shared abstract names
3. Implement validation that respects shared constraints

### Scoring Dimension Pattern

All cluster skills use multi-dimensional scoring with disclosed weights:

```yaml
Shared Scoring Structure:
  dimension_scores:
    - dimension_name:
        score: number (0-100)
        evidence_sources: array of citations
        interpretation: string
        calculation_method: string

  composite_score:
    score: number
        confidence: number (0-1)
        weights: object
        weights_rationale: string
```

**Implementation in speed-reading-active-recall-coach:**
- Reading Efficiency (20% weight) — Realistic performance assessment
- Comprehension Accuracy (25% weight) — Primary outcome measure
- Retention Durability (25% weight) — Primary outcome measure
- Myth-Resistance (15% weight) — Guard against false promises
- Strategy Effectiveness (15% weight) — Implementation quality

**Reuse Pattern:**
Other cluster skills should:
1. Identify 5-7 scoring dimensions relevant to their domain
2. Assign weights that sum to 1.0 with explicit rationale
3. Calculate confidence intervals based on data completeness
4. Provide evidence citations for every scored dimension

### Evidence Hierarchy Pattern

All cluster skills use consistent evidence ranking:

```yaml
Evidence Hierarchy (shared):
  1: Systematic reviews and meta-analyses
  2: Individual RCTs or controlled experiments
  3: Quasi-experimental studies
  4: Expert consensus / position papers
  5: Researcher-authored popular books
  6: Blog posts / commercial sites (verification required)
```

**Implementation:**
Every claim must cite a source with tier level disclosed.

**Example citation format:**
```markdown
Retrieval practice produces 30-50% better retention than rereading.

Source: Roediger & Karpicke (2006) - Tier 2 (RCT)
```

### Quality Gate Pattern

All cluster skills implement mandatory quality gates:

```yaml
Shared Gate Structure:
  gate_name:
    condition: string or boolean expression
    action_if_fail: string (block/warn/proceed_with_disclosure)
    remediation: array of steps
    documentation: string
```

**Shared Gates:**
1. **Intake Completeness** — Block if required fields missing
2. **Evidence Integrity** — Block if claims without sources
3. **Validation** — Block if inconsistencies detected
4. **Devil's Advocate** — Require challenge of major assumptions

### Output Structure Pattern

All cluster skills produce consistent output:

```yaml
Shared Output Structure:
  summary_and_headline_score:
    composite_score: number
    confidence: number
    key_finding: string

  dimension_scores: array

  findings:
    strengths: array
    gaps: array
    risks: array

  prioritized_roadmap:
    - rank: number
      action: string
      impact: string
      effort: string
      evidence: string

  sources_and_assumptions:
    citations: array
    assumptions: array

  disclaimer: string
```

## Reusable Components

### Measurement System Template

```python
class DomainMeasurement:
    """
    Template for measurement systems across cluster skills.
    """
    def __init__(self, domain_name):
        self.domain = domain_name
        self.metrics = {}
        self.baselines = {}

    def add_metric(self, name, calculation_method, evidence_source):
        """Add a new metric with calculation method."""
        self.metrics[name] = {
            'method': calculation_method,
            'source': evidence_source
        }

    def calculate_baseline(self, context):
        """Calculate expected baseline for given context."""
        # Domain-specific implementation
        pass

    def score_performance(self, actual, expected):
        """Score performance against baseline."""
        ratio = actual / expected
        return min(100, max(0, ratio * 100))

    def calculate_confidence(self, data_completeness):
        """Calculate confidence interval based on data quality."""
        return data_completeness
```

**Usage Example:**
```python
reading_measurement = DomainMeasurement('reading')
reading_measurement.add_metric('retention', calculate_retention_score, 'Cepeda 2008')
reading_measurement.add_metric('comprehension', calculate_comprehension, 'McNamara 2004')
```

### Action Prioritization Template

```python
def prioritize_actions(all_actions, current_scores, impact_weights):
    """
    Shared action prioritization algorithm.

    Args:
        all_actions: List of action dicts with impact_score, effort_score
        current_scores: Dict of current dimension scores
        impact_weights: Dict of priority weights by score level

    Returns:
        Sorted list of actions with priority_score
    """
    for action in all_actions:
        impact_boost = 0
        for dimension in action['impact_on']:
            current = current_scores.get(dimension, 70)
            if current < 60:
                impact_boost += impact_weights.get('urgent', 1.5)
            elif current < 70:
                impact_boost += impact_weights.get('moderate', 1.0)
            else:
                impact_boost += impact_weights.get('maintenance', 0.5)

        action['priority_score'] = (action['impact_score'] * impact_boost) / (action['effort_score'] / 10)

    return sorted(all_actions, key=lambda x: x['priority_score'], reverse=True)
```

### Checkpoint Template

```python
def create_checkpoint(phase_name, week, metrics, pass_criteria, remediation):
    """
    Shared checkpoint structure.
    """
    return {
        'name': f"{phase_name} Checkpoint",
        'week': week,
        'metrics': metrics,
        'pass_criteria': pass_criteria,
        'remediation': remediation
    }
```

## Cross-Skill References

### Shared Research Sources

**Cognitive Psychology Core:**
- Dunlosky et al. (2013) — Learning techniques utility ranking
- Roediger & Karpicke (2006) — Testing effect
- Cepeda et al. (2008) — Spaced repetition optimal intervals

**Foundational Frameworks:**
- Ebbinghaus (1885) — Forgetting curve
- Sweller (1988) — Cognitive load theory
- Nelson & Narens (1990) — Metacognitive monitoring

**Application Research:**
- Chi et al. (1994) — Self-explanation
- Pressley et al. (1987) — Elaborative interrogation
- Lally et al. (2010) — Habit formation (66 days)

### Shared Data Structures

**Intake Record:**
```json
{
  "intake_id": "uuid",
  "timestamp": "ISO8601",
  "skill_domain": "string",
  "core_profile": {...},
  "goals_and_constraints": {...},
  "context": {...},
  "validated": true,
  "validation_warnings": []
}
```

**Diagnostic Record:**
```json
{
  "diagnostic_id": "uuid",
  "timestamp": "ISO8601",
  "intake_id": "uuid",
  "dimension_scores": {...},
  "composite_score": {...},
  "findings": {...}
}
```

**Roadmap Record:**
```json
{
  "roadmap_id": "uuid",
  "timestamp": "ISO8601",
  "intake_id": "uuid",
  "diagnostic_id": "uuid",
  "phases": [...],
  "checkpoints": [...],
  "weekly_schedule": {...}
}
```

## Integration Guidelines

### For New Cluster Skills

When creating a new skill in this cluster:

1. **Adopt Shared Interfaces**
   - Use shared intake structure pattern
   - Implement shared scoring dimension pattern
   - Follow evidence hierarchy consistently
   - Implement shared quality gates

2. **Reference Shared Research**
   - Cite shared core sources when applicable
   - Add domain-specific sources to cluster knowledge base
   - Maintain evidence tier classification

3. **Provide Reusable Components**
   - Extract domain-agnostic components for reuse
   - Document new patterns for potential sharing
   - Update CLUSTER-INTEGRATION.md with new patterns

4. **Maintain Consistency**
   - Use similar output structure
   - Apply consistent terminology
   - Follow shared documentation style

### Cross-Skill Workflow

When multiple cluster skills are used together:

1. **Shared Intake Reuse**
   - Core profile data transfers between skills
   - Common context fields (constraints, background) shared
   - Validation results propagated

2. **Composite Analysis**
   - Scores from multiple skills can be combined
   - Cross-domain recommendations prioritized
   - Shared tracking across domains

3. **Unified Roadmap**
   - Roadmaps from multiple skills integrated
   - Checkpoints aligned where timing overlaps
   - Resource allocation coordinated

## Future Cluster Members

**Potential skills that would fit this cluster:**

1. **Memory technique coach** — Advanced memory systems (mnemonics, memory palaces)
2. **Note-taking optimizer** — Evidence-based note-taking strategies
3. **Focus and attention trainer** — Concentration and attention management
4. **Study scheduler** — Optimal study session timing and sequencing
5. **Skill acquisition accelerator** — General skill learning frameworks

Each should adopt shared interfaces and contribute reusable components.

## Version History

- **2026-07-02** — Initial cluster integration documentation for Phase 5 completion
- Defines shared interfaces, patterns, and reusable components
- Establishes guidelines for future cluster skills
