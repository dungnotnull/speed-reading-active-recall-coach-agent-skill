---
name: speed-reading-active-recall-coach__sub-learning-roadmap
description: Sub-skill of speed-reading-active-recall-coach — Sequence techniques and review cadence with measurable checkpoints.
---

## Purpose
Generate a prioritized, actionable learning roadmap that sequences reading improvement techniques, establishes review cadence, and defines measurable checkpoints. This sub-skill translates diagnostic findings into a concrete implementation plan.

## Inputs
- Structured intake record from `sub-reader-intake`
- Diagnostic scores from `sub-efficiency-diagnostic`
- Recall system design from `sub-recall-system`
- Comprehension scores from `sub-comprehension-scoring`
- Relevant entries from `SECOND-KNOWLEDGE-BRAIN.md`

## Core Frameworks Applied
1. **Deliberate practice (Ericsson)**
   - Sequence skills from simpler to complex
   - Focus on specific, measurable improvement goals

2. **Implementation intentions (Gollwitzer)**
   - Specific when/where/how for each practice session
   - Reduce intention-behavior gap

3. **Habit formation research (Lally et al.)**
   - 66-day average for habit formation
   - Cue-routine-reward structure

## Roadmap Generation Algorithm

### Phase Sequencing

```python
def generate_roadmap_phases(intake_data, diagnostic_scores):
    """
    Generate sequential learning phases based on current profile and goals.

    Returns: List of phases with duration, focus, and milestones
    """
    current_wpm = intake_data['profile']['current_wpm']
    target_wpm = intake_data['goals'].get('target_wpm', current_wpm * 1.3)
    material_type = intake_data['profile']['material_type']
    primary_purpose = intake_data['context']['primary_purpose']
    time_constraint = intake_data['goals'].get('time_constraint_weeks')

    # Assess starting point
    strategy_score = diagnostic_scores.get('strategy_effectiveness', 50)
    comprehension_score = diagnostic_scores.get('comprehension_accuracy', 70)
    retention_score = diagnostic_scores.get('retention_durability', 50)

    # Define phases based on needs
    phases = []

    # Phase 1: Foundation (always needed for strategy replacement)
    phases.append({
        'name': 'Foundation',
        'week': 1,
        'duration_weeks': 2,
        'focus': 'Replace ineffective strategies with evidence-based techniques',
        'primary_techniques': [
            'Immediate post-reading recall',
            'Basic question generation',
            'Confidence rating practice'
        ],
        'daily_time_minutes': intake_data['profile']['daily_reading_minutes'] + 10,
        'milestones': [
            'Complete 5 reading sessions with immediate recall',
            'Generate 20+ quality questions',
            'Establish consistent reading schedule'
        ],
        'success_criteria': '90% sessions include immediate recall',
        'priority': 'critical'
    })

    # Phase 2: Core Techniques
    phases.append({
        'name': 'Core Techniques',
        'week': 3,
        'duration_weeks': 3,
        'focus': 'Establish spaced repetition and deepen comprehension',
        'primary_techniques': [
            'Spaced repetition implementation',
            'Higher-order question types',
            'Self-explanation practice'
        ],
        'daily_time_minutes': intake_data['profile']['daily_reading_minutes'] + 15,
        'milestones': [
            'Complete first full spaced repetition cycle',
            'Achieve 70%+ accuracy on delayed tests',
            'Create 10+ synthesis/application questions'
        ],
        'success_criteria': '70% retention at 7 days',
        'priority': 'high'
    })

    # Phase 3: Integration
    phases.append({
        'name': 'Integration',
        'week': 6,
        'duration_weeks': 4,
        'focus': 'Integrate techniques into regular workflow',
        'primary_techniques': [
            'Advanced spaced repetition optimization',
            'Metacognitive calibration',
            'Strategy adaptation based on performance'
        ],
        'daily_time_minutes': intake_data['profile']['daily_reading_minutes'] + 10,
        'milestones': [
            'Adaptive schedule based on test performance',
            '85%+ calibration score',
            'Consistent 75%+ comprehension scores'
        ],
        'success_criteria': '75% comprehension, 80% retention at target interval',
        'priority': 'high'
    })

    # Phase 4: Optimization (if time allows)
    if not time_constraint or time_constraint >= 12:
        phases.append({
            'name': 'Optimization',
            'week': 10,
            'duration_weeks': 4,
            'focus': 'Fine-tune system for specific goals',
            'primary_techniques': [
                'Material-type-specific strategies',
                'Advanced application practice',
                'Teaching/explanation exercises'
            ],
            'daily_time_minutes': intake_data['profile']['daily_reading_minutes'] + 5,
            'milestones': [
                'Meet or exceed all target metrics',
                'Develop personal strategy adaptations',
                'Create teaching materials for key concepts'
            ],
            'success_criteria': '85%+ comprehension, 85%+ retention',
            'priority': 'medium'
        })

    # Phase 5: Maintenance
    phases.append({
        'name': 'Maintenance',
        'week': sum(p['duration_weeks'] for p in phases) + 1,
        'duration_weeks': 999,  # Ongoing
        'focus': 'Maintain gains and continue learning',
        'primary_techniques': [
            'Long-term spaced repetition',
            'Periodic comprehensive review',
            'New material integration'
        ],
        'daily_time_minutes': intake_data['profile']['daily_reading_minutes'] + 5,
        'milestones': [
            'Maintain 80%+ retention on previously learned material',
            'Integrate new learning with existing knowledge',
            'Adapt system to new material types'
        ],
        'success_criteria': 'Maintenance of all target metrics',
        'priority': 'ongoing'
    })

    return phases
```

### Action Item Prioritization

```python
def prioritize_action_items(diagnostic_scores, intake_data):
    """
    Prioritize action items by impact × effort.

    Returns: Sorted list of action items with priority scores
    """
    # Define potential actions
    all_actions = [
        {
            'id': 'implement_immediate_recall',
            'name': 'Implement immediate post-reading recall',
            'impact_on': ['retention_durability', 'comprehension_accuracy'],
            'impact_score': 35,  # Percentage point gain potential
            'effort_score': 40,  # 1-100 scale (lower = easier)
            'evidence': 'Roediger & Karpicke 2006',
            'implementation': 'After each reading session, spend 5 minutes writing recall without notes'
        },
        {
            'id': 'replace_rereading_with_testing',
            'name': 'Replace rereading with self-testing',
            'impact_on': ['retention_durability', 'strategy_effectiveness'],
            'impact_score': 30,
            'effort_score': 50,
            'evidence': 'Dunlosky et al. 2013',
            'implementation': 'Instead of rereading, test yourself with generated questions'
        },
        {
            'id': 'implement_spaced_repetition',
            'name': 'Implement spaced repetition schedule',
            'impact_on': ['retention_durability'],
            'impact_score': 40,
            'effort_score': 60,
            'evidence': 'Cepeda et al. 2008',
            'implementation': 'Follow 1-3-7-14-30 day review schedule with expanding intervals'
        },
        {
            'id': 'practice_higher_order_questions',
            'name': 'Practice higher-order question generation',
            'impact_on': ['comprehension_accuracy', 'comprehension_depth'],
            'impact_score': 25,
            'effort_score': 55,
            'evidence': 'Bloom 1956, Anderson 2001',
            'implementation': 'Generate application, analysis, and synthesis questions for key concepts'
        },
        {
            'id': 'add_confidence_rating',
            'name': 'Add confidence rating to practice',
            'impact_on': ['calibration_score'],
            'impact_score': 15,
            'effort_score': 20,
            'evidence': 'Nelson & Narens 1990',
            'implementation': 'Rate confidence 1-5 before checking answers'
        },
        {
            'id': 'implement_elaboration',
            'name': 'Implement elaborative interrogation',
            'impact_on': ['comprehension_accuracy', 'comprehension_depth'],
            'impact_score': 20,
            'effort_score': 45,
            'evidence': 'Pressley et al. 1987',
            'implementation': 'Ask "why is this true?" and provide explanations'
        },
        {
            'id': 'teaching_explanation',
            'name': 'Practice teaching/explanation',
            'impact_on': ['comprehension_depth', 'retention_durability'],
            'impact_score': 28,
            'effort_score': 70,
            'evidence': 'Feynman technique, Koh et al. 2019',
            'implementation': 'Explain concepts as if teaching someone else'
        },
        {
            'id': 'optimize_reading_speed',
            'name': 'Optimize reading speed for comprehension',
            'impact_on': ['reading_efficiency'],
            'impact_score': 15,
            'effort_score': 40,
            'evidence': 'Rayner et al. 2016',
            'implementation': 'Adjust speed based on material density; faster for preview, slower for dense content'
        }
    ]

    # Calculate priority scores for each action
    for action in all_actions:
        # Impact adjustment: higher priority for lowest-scoring dimensions
        impact_boost = 0
        for dimension in action['impact_on']:
            current_score = diagnostic_scores.get(dimension, 70)
            if current_score < 60:
                impact_boost += 1.5  # Urgent need
            elif current_score < 70:
                impact_boost += 1.0  # Moderate need
            else:
                impact_boost += 0.5  # Maintenance

        # Final priority score: (impact × boost) / effort
        action['priority_score'] = (action['impact_score'] * impact_boost) / (action['effort_score'] / 10)

    # Sort by priority score
    prioritized_actions = sorted(all_actions, key=lambda x: x['priority_score'], reverse=True)

    return prioritized_actions
```

### Checkpoint Design

```python
def design_checkpoints(phases, intake_data):
    """
    Design measurable checkpoints for roadmap progress.

    Returns: List of checkpoints with metrics and pass criteria
    """
    checkpoints = []
    current_week = 1

    for phase in phases:
        if phase['priority'] == 'ongoing':
            break  # Skip maintenance phase for initial checkpoints

        phase_end_week = current_week + phase['duration_weeks'] - 1

        checkpoint = {
            'name': f"{phase['name']} Checkpoint",
            'week': phase_end_week,
            'phase_focus': phase['focus'],
            'metrics': [],
            'pass_criteria': [],
            'remediation': []
        }

        # Define metrics based on phase
        if phase['name'] == 'Foundation':
            checkpoint['metrics'] = [
                {
                    'metric': 'sessions_with_immediate_recall',
                    'target': '90%',
                    'measurement': 'Count sessions with immediate recall / total sessions'
                },
                {
                    'metric': 'questions_generated',
                    'target': '20+',
                    'measurement': 'Total unique questions generated'
                },
                {
                    'metric': 'schedule_consistency',
                    'target': '5+ sessions per week',
                    'measurement': 'Sessions completed / planned sessions'
                }
            ]
            checkpoint['pass_criteria'] = [
                'Immediate recall in 90% of sessions',
                'At least 20 quality questions generated',
                'Consistent reading schedule established'
            ]
            checkpoint['remediation'] = [
                'If < 80% recall: Review session protocol and reduce barriers',
                'If < 15 questions: Practice question generation templates',
                'If inconsistent: Identify scheduling obstacles and adjust'
            ]

        elif phase['name'] == 'Core Techniques':
            checkpoint['metrics'] = [
                {
                    'metric': 'retention_at_7_days',
                    'target': '70%',
                    'measurement': 'Delayed test accuracy at day 7'
                },
                {
                    'metric': 'higher_order_questions',
                    'target': '10+',
                    'measurement': 'Application/analysis/synthesis questions'
                },
                {
                    'metric': 'spaced_repetition_compliance',
                    'target': '80%',
                    'measurement': 'Scheduled reviews completed'
                }
            ]
            checkpoint['pass_criteria'] = [
                '70%+ retention on 7-day delayed tests',
                'At least 10 higher-order questions created',
                '80% compliance with spaced repetition schedule'
            ]
            checkpoint['remediation'] = [
                'If retention < 70%: Shorten intervals or increase review frequency',
                'If < 10 higher-order: Practice application question templates',
                'If compliance < 80%: Simplify schedule or reduce review load'
            ]

        elif phase['name'] == 'Integration':
            checkpoint['metrics'] = [
                {
                    'metric': 'comprehension_score',
                    'target': '75%',
                    'measurement': 'Overall comprehension score from tests'
                },
                {
                    'metric': 'calibration_score',
                    'target': '85%',
                    'measurement': 'Metacognitive calibration accuracy'
                },
                {
                    'metric': 'retention_at_target',
                    'target': '80%',
                    'measurement': f"Retention at {intake_data['goals']['retention_days']} days"
                }
            ]
            checkpoint['pass_criteria'] = [
                '75%+ overall comprehension score',
                '85%+ calibration score',
                '80%+ retention at target interval'
            ]
            checkpoint['remediation'] = [
                'If comprehension < 75%: Review question quality and coverage',
                'If calibration < 85%: Practice confidence rating',
                'If retention < 80%: Adjust spaced repetition intervals'
            ]

        checkpoints.append(checkpoint)
        current_week = phase_end_week + 1

    return checkpoints
```

## Output Structure

```json
{
  "roadmap_id": "uuid",
  "timestamp": "2026-07-02T10:00:00Z",
  "intake_id": "reference",
  "diagnostic_id": "reference",

  "roadmap_summary": {
    "total_duration_weeks": 10,
    "phases_count": 4,
    "estimated_time_commitment_minutes_per_day": 45,
    "primary_focus": "Replace ineffective strategies with evidence-based techniques",
    "expected_outcomes": [
      "30-40% improvement in retention",
      "15-20% improvement in comprehension",
      "Elimination of fluency illusion from rereading"
    ]
  },

  "prioritized_actions": [
    {
      "rank": 1,
      "action_id": "implement_spaced_repetition",
      "name": "Implement spaced repetition schedule",
      "priority_score": 8.5,
      "impact_score": 40,
      "effort_score": 60,
      "impact_on": ["retention_durability"],
      "evidence": "Cepeda et al. 2008 - Expanding intervals improve retention",
      "implementation": "Follow 1-3-7-14-30 day review schedule",
      "expected_gain": "+35-40% retention improvement",
      "implementation_time": "Week 1-2",
      "tools_required": ["Calendar or SRS app"]
    },
    {
      "rank": 2,
      "action_id": "implement_immediate_recall",
      "name": "Implement immediate post-reading recall",
      "priority_score": 7.8,
      "impact_score": 35,
      "effort_score": 40,
      "impact_on": ["retention_durability", "comprehension_accuracy"],
      "evidence": "Roediger & Karpicke 2006 - Testing effect",
      "implementation": "After each reading session, spend 5 minutes writing recall without notes",
      "expected_gain": "+25-30% retention, +10% comprehension",
      "implementation_time": "Immediate (Week 1)",
      "tools_required": ["Notebook or app"]
    },
    {
      "rank": 3,
      "action_id": "replace_rereading_with_testing",
      "name": "Replace rereading with self-testing",
      "priority_score": 6.9,
      "impact_score": 30,
      "effort_score": 50,
      "impact_on": ["retention_durability", "strategy_effectiveness"],
      "evidence": "Dunlosky et al. 2013 - Low utility of rereading",
      "implementation": "Instead of rereading, test yourself with generated questions",
      "expected_gain": "+20% retention vs rereading",
      "implementation_time": "Week 1-3",
      "tools_required": ["Question bank"]
    },
    {
      "rank": 4,
      "action_id": "teaching_explanation",
      "name": "Practice teaching/explanation",
      "priority_score": 5.2,
      "impact_score": 28,
      "effort_score": 70,
      "impact_on": ["comprehension_depth", "retention_durability"],
      "evidence": "Koh et al. 2019 - Teaching improves learning",
      "implementation": "Explain concepts as if teaching someone else",
      "expected_gain": "+20% comprehension depth, +15% retention",
      "implementation_time": "Week 3-6",
      "tools_required": ["Practice partner or recording"]
    }
  ],

  "phases": [
    {
      "phase": 1,
      "name": "Foundation",
      "week_start": 1,
      "week_end": 2,
      "duration_weeks": 2,
      "focus": "Replace ineffective strategies with evidence-based techniques",
      "daily_time_minutes": 40,
      "primary_techniques": [
        "Immediate post-reading recall",
        "Basic question generation",
        "Confidence rating practice"
      ],
      "action_items": ["implement_immediate_recall", "add_confidence_rating"],
      "milestones": [
        "Complete 5 reading sessions with immediate recall",
        "Generate 20+ quality questions",
        "Establish consistent reading schedule"
      ],
      "success_criteria": "90% sessions include immediate recall",
      "checkpoint": {
        "week": 2,
        "metrics": [
          {"metric": "sessions_with_immediate_recall", "target": "90%"},
          {"metric": "questions_generated", "target": "20+"},
          {"metric": "schedule_consistency", "target": "5+ sessions/week"}
        ]
      }
    },
    {
      "phase": 2,
      "name": "Core Techniques",
      "week_start": 3,
      "week_end": 5,
      "duration_weeks": 3,
      "focus": "Establish spaced repetition and deepen comprehension",
      "daily_time_minutes": 45,
      "primary_techniques": [
        "Spaced repetition implementation",
        "Higher-order question types",
        "Self-explanation practice"
      ],
      "action_items": ["implement_spaced_repetition", "practice_higher_order_questions"],
      "milestones": [
        "Complete first full spaced repetition cycle",
        "Achieve 70%+ accuracy on delayed tests",
        "Create 10+ synthesis/application questions"
      ],
      "success_criteria": "70% retention at 7 days",
      "checkpoint": {
        "week": 5,
        "metrics": [
          {"metric": "retention_at_7_days", "target": "70%"},
          {"metric": "higher_order_questions", "target": "10+"},
          {"metric": "spaced_repetition_compliance", "target": "80%"}
        ]
      }
    },
    {
      "phase": 3,
      "name": "Integration",
      "week_start": 6,
      "week_end": 9,
      "duration_weeks": 4,
      "focus": "Integrate techniques into regular workflow",
      "daily_time_minutes": 40,
      "primary_techniques": [
        "Advanced spaced repetition optimization",
        "Metacognitive calibration",
        "Strategy adaptation based on performance"
      ],
      "action_items": ["replace_rereading_with_testing", "teaching_explanation"],
      "milestones": [
        "Adaptive schedule based on test performance",
        "85%+ calibration score",
        "Consistent 75%+ comprehension scores"
      ],
      "success_criteria": "75% comprehension, 80% retention at target interval",
      "checkpoint": {
        "week": 9,
        "metrics": [
          {"metric": "comprehension_score", "target": "75%"},
          {"metric": "calibration_score", "target": "85%"},
          {"metric": "retention_at_target", "target": "80%"}
        ]
      }
    }
  ],

  "checkpoints": [
    {
      "name": "Foundation Checkpoint",
      "week": 2,
      "phase_focus": "Replace ineffective strategies",
      "metrics": [
        {
          "metric": "sessions_with_immediate_recall",
          "target": "90%",
          "measurement": "Count sessions with immediate recall / total sessions"
        },
        {
          "metric": "questions_generated",
          "target": "20+",
          "measurement": "Total unique questions generated"
        }
      ],
      "pass_criteria": [
        "Immediate recall in 90% of sessions",
        "At least 20 quality questions generated"
      ],
      "remediation": [
        "If < 80% recall: Review session protocol and reduce barriers",
        "If < 15 questions: Practice question generation templates"
      ]
    }
  ],

  "weekly_schedule_template": {
    "week_day": "Monday",
    "reading_sessions": [
      {
        "time": "08:00-08:30",
        "activity": "Reading session",
        "duration_minutes": 30,
        "post_session": "5-minute immediate recall"
      }
    ],
    "review_sessions": [
      {
        "time": "20:00-20:15",
        "activity": "Spaced repetition review",
        "duration_minutes": 15,
        "focus": "Day-1 and Day-3 material"
      }
    ]
  },

  "tracking_system": {
    "daily_log": {
      "fields": [
        "reading_session_completed",
        "pages_read",
        "immediate_recall_done",
        "questions_generated",
        "review_sessions_completed",
        "confidence_ratings"
      ],
      "format": "Spreadsheet or app"
    },
    "weekly_metrics": {
      "calculate": [
        "sessions_with_recall_percentage",
        "total_questions_generated",
        "review_compliance_percentage",
        "average_test_accuracy"
      ]
    },
    "milestone_tracking": {
      "milestones": [
        "First day-7 delayed test",
        "First complete spaced repetition cycle",
        "Achievement of target comprehension score",
        "Achievement of target retention score"
      ]
    }
  },

  "adaptation_rules": {
    "if_behind_schedule": {
      "condition": "Checkpoint metrics < 80% of target",
      "actions": [
        "Identify specific bottleneck (time, technique, motivation)",
        "Reduce friction for low-compliance activities",
        "Add implementation intentions for missed sessions"
      ]
    },
    "if_ahead_of_schedule": {
      "condition": "Checkpoint metrics > 110% of target",
      "actions": [
        "Consider accelerating next phase",
        "Add optional advanced techniques",
        "Increase complexity of practice material"
      ]
    },
    "if_plateaued": {
      "condition": "No improvement for 2 consecutive checkpoints",
      "actions": [
        "Review and adjust question quality",
        "Check for calibration drift",
        "Introduce novel material types",
        "Consider advanced technique variation"
      ]
    }
  },

  "evidence_base_summary": {
    "spaced_repetition": {
      "source": "Cepeda et al. (2008). Psychological Science",
      "finding": "Expanding intervals produce superior long-term retention"
    },
    "testing_effect": {
      "source": "Roediger & Karpicke (2006). Perspectives on Psychological Science",
      "finding": "Testing enhances later retention more than restudy"
    },
    "question_generation": {
      "source": "Bielaczyc et al. (1995). Journal of Educational Psychology",
      "finding": "Self-generated questions improve encoding"
    },
    "calibration": {
      "source": "Nelson & Narens (1990). Metacognition",
      "finding": "Accurate self-monitoring improves study efficiency"
    }
  }
}
```

## Outputs
- Prioritized action items ranked by impact × effort
- Phase-based learning sequence with timelines
- Measurable checkpoints with pass/fail criteria
- Weekly schedule templates
- Tracking system specifications
- Adaptation rules for different scenarios
- Evidence citations for all recommendations

## Quality Gate
- [ ] Actions prioritized by calculated impact × effort
- [ ] Phases logically sequenced from simpler to complex
- [ ] Checkpoints have measurable metrics
- [ ] Timeline accounts for habit formation (66 days average)
- [ ] All recommendations cite evidence sources
- [ ] Adaptation rules specified for various scenarios
- [ ] Implementation details provided (tools, time, steps)

## Error Handling

If time constraints are prohibitive:
```json
{
  "status": "adjusted_for_constraints",
  "message": "Timeline extended to accommodate realistic skill development",
  "original_timeline": "8 weeks",
  "adjusted_timeline": "12 weeks",
  "reason": "Research indicates 66+ days for habit formation; compressed timeline would reduce effectiveness",
  "options": [
    "Proceed with adjusted timeline for optimal results",
    "Maintain original timeline with reduced scope (foundational techniques only)",
    "Increase daily time commitment by 15 minutes for accelerated timeline"
  ]
}
```

If diagnostic scores indicate significant gaps:
```json
{
  "status": "foundation_first",
  "message": "Current strategy effectiveness (30%) requires priority focus",
  "adjustment": "Extended foundation phase from 2 to 4 weeks",
  "reason": "Replacing deeply ingrained ineffective strategies requires additional practice",
  "expected_outcome": "Stronger foundation improves effectiveness of later phases"
}
```
