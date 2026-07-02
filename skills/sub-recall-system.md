---
name: speed-reading-active-recall-coach__sub-recall-system
description: Sub-skill of speed-reading-active-recall-coach — Design active-recall + spaced-repetition workflow (question generation, review schedule).
---

## Purpose
Design and implement an evidence-based active recall and spaced repetition system tailored to the user's reading goals, material type, and retention requirements. This sub-skill produces actionable workflows for long-term retention.

## Inputs
- Structured intake record from `sub-reader-intake`
- Diagnostic scores from `sub-efficiency-diagnostic`
- Relevant entries from `SECOND-KNOWLEDGE-BRAIN.md`

## Core Frameworks Applied
1. **Retrieval practice / testing effect (Roediger & Karpicke)**
   - Active recall superior to rereading for long-term retention
   - Testing enhances later retention more than additional study

2. **Spaced repetition (Ebbinghaus / SuperMemo / Anki)**
   - Expanding intervals defeat forgetting curve
   - Optimal spacing: 1 day, 3 days, 7 days, 14 days, 30 days

3. **Cognitive load theory (Sweller)**
   - Manage working memory during question generation
   - Segment complex material into manageable chunks

## Question Generation Framework

### Question Types by Material Type

```yaml
Narrative/General:
  - Factual: "What happened when [character] encountered [situation]?"
  - Causal: "Why did [character] make [decision]?"
  - Thematic: "How does this scene illustrate the theme of [theme]?"
  - Connection: "How does this relate to [earlier event]?"

Technical/Academic:
  - Definition: "Define [concept] in your own words"
  - Application: "How would [concept] apply to [scenario]?"
  - Comparison: "What are the key differences between [X] and [Y]?"
  - Mechanism: "Explain the process by which [system] achieves [outcome]"
  - Problem-solving: "Given [conditions], calculate/explain [result]"

Professional/Business:
  - Implication: "What are the business implications of [finding]?"
  - Strategy: "How would this principle apply to [business situation]?"
  - Framework: "Place this concept within the [named] framework"
  - Action: "What action should be taken based on [principle]?"

Reference/Lookup:
  - Location: "Where would you find information about [topic]?"
  - Structure: "How is this reference organized for [purpose]?"
  - Cross-reference: "What related topics should be consulted for [query]?"
```

### Question Quality Scoring

```python
def score_question_quality(question, material_context):
    """
    Score question 0-100 based on retrieval-practice research.
    Higher scores = better retention outcomes.
    """
    score = 50  # Baseline for any recall attempt

    # Bonus factors
    # 1. Requires synthesis (vs verbatim)
    if any(word in question.lower() for word in ['explain', 'why', 'how', 'compare']):
        score += 20

    # 2. Targets key concepts (not trivial details)
    if not any(trivial in question.lower() for trivial in ['what color', 'what page', 'exact word']):
        score += 15

    # 3. Requires application (vs recall only)
    if any(word in question.lower() for word in ['apply', 'would you', 'scenario']):
        score += 15

    # 4. Creates connections (vs isolated facts)
    if any(word in question.lower() for word in ['relate to', 'connect', 'similar']):
        score += 10

    # Penalty factors
    # 1. Yes/no questions (low retrieval demand)
    if question.strip().endswith('?') and question.count('?') == 1:
        first_word = question.split()[0].lower()
        if first_word in ['is', 'are', 'was', 'were', 'do', 'does', 'did', 'can', 'will', 'should']:
            score -= 20

    # 2. Multiple choice without explanation
    if 'select' in question.lower() or 'choose' in question.lower():
        if 'explain' not in question.lower():
            score -= 15

    return min(100, max(0, score))
```

### Question Generation Templates

**After Reading Session (Immediate Recall):**
```yaml
Section Summary Questions:
  - "In one sentence, what was the main point of this section?"
  - "What are the three key takeaways from this chapter?"
  - "How does this information connect to what you already know?"

Key Concept Questions:
  - "Explain [concept_name] as if teaching it to someone else"
  - "What would be a good example or non-example of [concept]?"
  - "How would you summarize [process] in three steps?"

Application Questions:
  - "Based on this reading, how would you handle [situation]?"
  - "What from this reading could you apply tomorrow?"
  - "What contradiction did you notice between this and [other_source]?"
```

**For Later Review (Delayed Recall):**
```yaml
Integration Questions:
  - "How does [concept from chapter 1] relate to [concept from chapter 5]?"
  - "What patterns emerge across all the authors' arguments?"
  - "Create a framework that organizes all the key concepts"

Critical Thinking Questions:
  - "What are the limitations of the claims in this reading?"
  - "How would [author] respond to [criticism]?"
  - "What additional evidence would strengthen/weaken the argument?"

Self-Explanation Questions:
  - "Why does [formula] work rather than [alternative]?"
  - "What's the reasoning behind [recommendation]?"
  - "If [condition] changed, what would break in this model?"
```

## Spaced Repetition Schedule Design

### Interval Calculation Algorithm

```python
def calculate_review_schedule(retention_days, retention_threshold, difficulty_level='medium'):
    """
    Generate expanding-interval review schedule based on:
    - Retention target duration
    - Desired retention threshold
    - Material difficulty

    Returns: List of (day_number, review_type, questions_count)
    """
    # Base intervals from SuperMemo/Anki research
    base_intervals = [1, 3, 7, 14, 30, 60, 90]

    # Difficulty modifiers
    difficulty_multipliers = {
        'low': 1.3,      # Space out more for easier material
        'medium': 1.0,
        'high': 0.7      # Compress for difficult material
    }

    multiplier = difficulty_multipliers.get(difficulty_level, 1.0)

    # Calculate actual intervals
    schedule = []
    cumulative_day = 0

    for interval in base_intervals:
        cumulative_day += int(interval * multiplier)

        # Stop if beyond retention target
        if cumulative_day > retention_days:
            break

        # Determine review type based on interval
        if cumulative_day <= 1:
            review_type = 'immediate_recall'
            questions_count = 5
        elif cumulative_day <= 7:
            review_type = 'short_term_check'
            questions_count = 8
        elif cumulative_day <= 30:
            review_type = 'medium_term_reinforcement'
            questions_count = 10
        else:
            review_type = 'long_term_maintenance'
            questions_count = 12

        schedule.append({
            'day': cumulative_day,
            'review_type': review_type,
            'questions_count': questions_count,
            'estimated_duration_minutes': questions_count * 2
        })

    return schedule
```

### Adaptive Scheduling

```python
def adjust_schedule_based_on_performance(schedule, performance_history):
    """
    Adjust future intervals based on actual recall performance.

    performance_history: List of {day, correct_percentage, questions_asked}
    """
    adjusted_schedule = []

    for session in schedule:
        # Find if there's performance data for this session
        prior_performance = next(
            (p for p in performance_history if p['day'] == session['day']),
            None
        )

        if prior_performance:
            accuracy = prior_performance['correct_percentage']

            # Adjust next intervals based on performance
            if accuracy >= 90:
                # Strong mastery: increase next interval by 50%
                session['note'] = "Strong recall - intervals can be extended"
                session['suggested_multiplier'] = 1.5
            elif accuracy >= 70:
                # Adequate: keep intervals
                session['note'] = "Adequate recall - maintain schedule"
                session['suggested_multiplier'] = 1.0
            else:
                # Weak: decrease next interval by 40%
                session['note'] = "Weak recall - shorten intervals for reinforcement"
                session['suggested_multiplier'] = 0.6

                # Increase questions for weak areas
                session['questions_count'] = int(session['questions_count'] * 1.3)

        adjusted_schedule.append(session)

    return adjusted_schedule
```

## Session Protocol Design

### Immediate Post-Reading Session (Day 0)

**Duration:** 10-15 minutes
**Timing:** Within 1 hour of reading completion

**Protocol:**
```yaml
Step 1: Section Summary (3 minutes):
  - Write one-sentence summary of each major section
  - Identify 3 key concepts from the material

Step 2: Key Concept Testing (7 minutes):
  - Generate 5 questions requiring explanation of key concepts
  - Answer each without looking at source
  - Check answers and mark uncertain responses

Step 3: Connection Mapping (5 minutes):
  - Map connections between new material and prior knowledge
  - Identify 2-3 places this information could be applied

Output:
  - Summary notes
  - 5 generated questions with self-graded answers
  - Connection map
  - Flagged concepts for next review
```

### Short-Term Review (Days 1-7)

**Duration:** 15-20 minutes
**Frequency:** Day 1, Day 3, Day 7

**Protocol:**
```yaml
Step 1: Recall Attempt (5 minutes):
  - Without notes, write down everything remembered
  - Rate confidence for each item (high/medium/low)

Step 2: Question Review (10 minutes):
  - Answer 8 generated questions without source
  - Focus on concepts flagged as low confidence in prior session
  - For incorrect answers: identify what was missed

Step 3: Strategic Review (5 minutes):
  - Review only sections where recall failed
  - Generate 1-2 new questions for weak areas
  - Update connection map with new insights

Output:
  - Recall accuracy percentage
  - Updated question bank with new weak-area questions
  - Adjusted confidence ratings
```

### Medium-Term Review (Days 14-30)

**Duration:** 20-25 minutes
**Frequency:** Day 14, Day 30

**Protocol:**
```yaml
Step 1: Comprehensive Recall (8 minutes):
  - Free recall of entire material
  - Structure recall by major themes/sections
  - Identify gaps in knowledge

Step 2: Question Deep-Dive (12 minutes):
  - Answer 10 questions requiring synthesis
  - Include application and comparison questions
  - Explain concepts "as if teaching"

Step 3: Integration Exercise (5 minutes):
  - Create framework organizing all concepts
  - Identify relationships between concepts
  - Generate real-world application scenarios

Output:
  - Comprehensive retention assessment
  - Synthesis questions for long-term review
  - Application framework
```

### Long-Term Maintenance (Day 60+)

**Duration:** 15-20 minutes per session
**Frequency:** Adjust based on performance

**Protocol:**
```yaml
Step 1: Quick Recall Check (5 minutes):
  - Rapid-fire questions on core concepts
  - Focus on previously weak areas

Step 2: Application Testing (10 minutes):
  - Scenario-based questions
  - "How would you explain this to [audience]?"
  - Cross-domain application challenges

Step 3: Knowledge Refresh (5 minutes):
  - Scan original material for forgotten points
  - Update questions based on new perspectives
  - Note connections to recent learning

Output:
  - Retention maintenance assessment
  - Updated question bank
  - Integration notes with other learning
```

## Output Structure

```json
{
  "recall_system_id": "uuid",
  "timestamp": "2026-07-02T10:00:00Z",
  "intake_id": "reference",
  "diagnostic_id": "reference",

  "system_parameters": {
    "retention_target_days": 30,
    "retention_threshold_percent": 80,
    "material_difficulty": "high",
    "estimated_weekly_time_minutes": 60
  },

  "question_generation_guide": {
    "material_type": "technical",
    "recommended_question_types": [
      "definition",
      "application",
      "comparison",
      "mechanism_explanation",
      "problem_solving"
    ],
    "questions_per_reading_session": 5,
    "question_quality_threshold": 70,
    "examples": [
      {
        "type": "definition",
        "template": "Explain [concept] in your own words and provide an example",
        "rationale": "Requires paraphrasing, demonstrating understanding"
      },
      {
        "type": "application",
        "template": "Given [scenario], how would [principle] apply? What would you expect?",
        "rationale": "Tests transfer of learning to new contexts"
      }
    ]
  },

  "review_schedule": [
    {
      "day": 1,
      "review_type": "immediate_recall",
      "questions_count": 5,
      "estimated_duration_minutes": 10,
      "focus_areas": ["key_concepts", "main_arguments"],
      "protocol": "See Session Protocol: Immediate Post-Reading"
    },
    {
      "day": 3,
      "review_type": "short_term_check",
      "questions_count": 8,
      "estimated_duration_minutes": 15,
      "focus_areas": ["weak_areas_from_day1", "connections"],
      "protocol": "See Session Protocol: Short-Term Review"
    },
    {
      "day": 7,
      "review_type": "short_term_check",
      "questions_count": 8,
      "estimated_duration_minutes": 15,
      "focus_areas": ["comprehensive_recall", "integration"],
      "protocol": "See Session Protocol: Short-Term Review"
    },
    {
      "day": 14,
      "review_type": "medium_term_reinforcement",
      "questions_count": 10,
      "estimated_duration_minutes": 20,
      "focus_areas": ["synthesis", "application"],
      "protocol": "See Session Protocol: Medium-Term Review"
    },
    {
      "day": 30,
      "review_type": "medium_term_reinforcement",
      "questions_count": 10,
      "estimated_duration_minutes": 20,
      "focus_areas": ["long_term_retention", "framework_building"],
      "protocol": "See Session Protocol: Medium-Term Review"
    }
  ],

  "adaptation_rules": {
    "strong_performance": {
      "threshold_percent": 90,
      "action": "Extend next interval by 50%, maintain current question count",
      "evidence": "Mastery allows longer retention intervals"
    },
    "adequate_performance": {
      "threshold_percent": 70,
      "action": "Maintain current schedule, continue monitoring",
      "evidence": "Standard retention progression"
    },
    "weak_performance": {
      "threshold_percent": 69,
      "action": "Reduce next interval by 40%, increase questions by 30%",
      "evidence": "Additional reinforcement needed for retention"
    }
  },

  "implementation_tools": {
    "digital_options": [
      {
        "name": "Anki",
        "type": "spaced_repetition_software",
        "url": "https://apps.ankiweb.net/",
        "benefits": ["automated scheduling", "cross-platform", "free"],
        "evidence_base": "SuperMemo algorithm research"
      },
      {
        "name": "RemNote",
        "type": "spaced_repetition_software",
        "url": "https://www.remnote.com/",
        "benefits": ["integrated note-taking", "PDF annotation"],
        "evidence_base": "Leitner system variations"
      }
    ],
    "manual_options": [
      {
        "name": "Calendar-based review",
        "type": "manual",
        "requirements": ["calendar app", "question document"],
        "benefits": ["full control", "no software learning curve"],
        "drawbacks": ["requires self-discipline", "manual tracking"]
      },
      {
        "name": "Physical flashcards",
        "type": "manual",
        "requirements": ["index cards", "storage box"],
        "benefits": ["tactile learning", "no screen time"],
        "drawbacks": ["difficult to edit", "limited space per card"]
      }
    ]
  },

  "session_protocols": {
    "immediate_post_reading": {
      "duration_minutes": 15,
      "steps": [
        "Write one-sentence summary of each section",
        "Generate and answer 5 key concept questions",
        "Map connections to prior knowledge",
        "Flag uncertain concepts for next review"
      ]
    },
    "short_term_review": {
      "duration_minutes": 15,
      "steps": [
        "Free recall without notes",
        "Answer 8 focus questions",
        "Review only missed items",
        "Generate new questions for weak areas"
      ]
    },
    "medium_term_review": {
      "duration_minutes": 20,
      "steps": [
        "Comprehensive free recall by theme",
        "Answer 10 synthesis questions",
        "Create organizing framework",
        "Develop application scenarios"
      ]
    },
    "long_term_maintenance": {
      "duration_minutes": 15,
      "steps": [
        "Quick core-concept check",
        "Application scenario testing",
        "Targeted refresh of forgotten material"
      ]
    }
  },

  "evidence_summary": {
    "retrieval_practice": {
      "key_finding": "Testing enhances later retention more than additional study",
      "source": "Roediger & Karpicke (2006). Psychological Science",
      "application": "Every review includes recall attempt before restudy"
    },
    "spaced_repetition": {
      "key_finding": "Expanding intervals produce better long-term retention than massed practice",
      "source": "Cepeda et al. (2008). Psychological Science",
      "application": "Schedule follows 1-3-7-14-30 day pattern with adaptation"
    },
    "question_generation": {
      "key_finding": "Self-generated questions produce deeper encoding than provided questions",
      "source": "Bielaczyc et al. (1995). Journal of Educational Psychology",
      "application": "System teaches question generation templates"
    },
    "elaborative_interrogation": {
      "key_finding": "Asking 'why' questions during learning improves comprehension",
      "source": "Pressley et al. (1987). Educational Psychologist",
      "application": "Templates include explanation and justification requirements"
    }
  }
}
```

## Outputs
- Complete question generation guide with material-specific templates
- Scheduled review calendar with time estimates
- Adaptation rules based on performance
- Session protocols for each review type
- Tool recommendations (digital and manual)
- Evidence citations for all recommendations

## Quality Gate
- [ ] Question generation tied to material type and learning goals
- [ ] All intervals evidence-based from named frameworks
- [ ] Adaptation rules specified for different performance levels
- [ ] Session protocols actionable with time estimates
- [ ] Multiple implementation options provided
- [ ] Every recommendation cites research source
- [ ] System accounts for material difficulty and time constraints

## Error Handling
If constraints prevent standard schedule:
1. Calculate minimum viable schedule
2. Explain tradeoffs explicitly
3. Provide tiered options (minimal/standard/optimal)
4. Recommend realistic approach given constraints

Example:
```
Your daily reading time (15 minutes) is below recommended minimum for
standard spaced repetition schedule with technical material.

Options:

MINIMAL (15 min/day):
- Immediate recall only after reading
- Tradeoff: Expected retention ~40% at 30 days (below your 80% target)

STANDARD (30 min/day):
- Full schedule as outlined above
- Tradeoff: Requires 15 additional minutes daily
- Expected retention: 75-85% at 30 days

OPTIMAL (45 min/day):
- Full schedule + weekly synthesis sessions
- Expected retention: 85-95% at 30 days

Recommendation: Consider increasing daily time to 30 minutes to meet
your retention target, or adjust target to 60% retention for minimal schedule.
```
