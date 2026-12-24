# Gym Knowledge Skill for AI Assistants

A comprehensive, indexed knowledge base for gym/workout questions that AI assistants can query to provide accurate fitness guidance, workout splitting, exercise information, and training advice.

## 📚 **What This Skill Provides**

This skill gives AI assistants access to a structured, searchable gym knowledge base covering:

- **Workout day splitting strategies** (Full Body, Upper/Lower, PPL, Bro-Split, hybrids)
- **Exercise databases** with muscles targeted, proper form, and variations
- **Training principles** (progressive overload, progressive overload, periodization)
- **Recovery and best practices** (nutrition, sleep, deloads, injury prevention)
- **Goal-specific routines** (strength, hypertrophy, fat loss, athletic performance)
- **Experience-level guidance** (beginner, intermediate, advanced)
- **Programming templates** and sample schedules

## 🔍 **How AI Assistants Can Use This Skill**

### **Query Examples**

```
> "I can train 4 days/week, I'm intermediate, goal is hypertrophy - what split should I use?"
> "What are the best compound exercises for chest development with proper form?"
> "Design a beginner full-body routine 3 days/week with 45-minute sessions"
> "How should I structure progressive overload for deadlifts?"
> "What's the optimal rest between sets for muscle growth?"
> "I have a shoulder injury - what exercises should I avoid and substitute?"
```

### **Supported Query Topics**

| Category | Example Queries |
|----------|-----------------|
| **Splitting** | "4 days/week intermediate hypertrophy split", "upper lower vs push pull legs for natural trainees" |
| **Exercises** | "best quad exercises for knee health", "proper squat depth and form cues", "dumbbell vs barbell row comparison" |
| **Programming** | "5x5 intermediate routine", "German Volume Training structure", "PPL weekly progression" |
| **Nutrition/Recovery** "protein intake for muscle gain", "deload week schedule", "sleep optimization for lifters" |
| **Injury/Rehab** | "exercises for rotator cuff rehab", "squat alternatives for back pain", "warm-up routines for lifting" |

## 📁 **Skill Structure**

```
gym-knowledge/
├── SKILL.md                    # This file - skill description and usage
├── references/                 # Indexed knowledge base (never edit these directly)
│   ├── splitting-guide.md      # Workout split selection matrix and guides
│   ├── exercise-database.md    # Curated exercise database with form guides
│   ├── principles.md           # Training principles and methodologies
│   ├── goal-guides.md          # Goal-specific programming guides
│   ├── recovery-best-practices.md  # Nutrition, sleep, recovery protocols
│   ├── injury-substitutions.md # Exercise substitutions for common injuries
│   ├── experience-levels.md    # Beginner/intermediate/advanced progressions
│   └── prompt-template.md      # Standardized prompt format for AI queries
├── data/                       # Structured data files (JSON, CSV)
│   ├── exercise-catalog.json   # Machine-readable exercise database
│   ├── split-matrix.json       # Split selection lookup table
│   └── goal-profiles.json      # Goal-based routine profiles
└── tools/                      # Query/utility scripts (optional)
    └── query_gym_knowledge.py  # Helper script for AI assistants
```

## 🎯 **Quick Start - For AI Assistants**

### **Method 1: Reference the Skill File**

Copy this prompt and give it to any AI assistant:

```
You have access to the Gym Knowledge Skill. I want to ask gym-related fitness questions. Please use the indexed knowledge base to answer accurately.

Here is my question: [INSERT YOUR QUESTION]

Please provide:
- The relevant information from the gym knowledge base
- A practical actionable answer
- Any relevant warnings or considerations
```

### **Method 2: Use the Prompt Template**

```
You are a fitness expert with access to a comprehensive gym knowledge base. The knowledge base covers:

1. Workout day splitting strategies (full body, upper/lower, PPL, bro-split, hybrids)
2. Exercise databases with muscles targeted, proper form, and variations  
3. Training principles (progressive overload, periodization, autoregulation)
4. Goal-specific routines (strength, hypertrophy, fat loss, maintenance)
5. Recovery and best practices (nutrition, sleep, deloads, injury prevention)
6. Experience-level guidance (beginner 0-6 months, intermediate 6-18 months, advanced 18+ months)

The knowledge is indexed and searchable. Please answer the user's question using this knowledge base, providing:
- The optimal split/solution for their specific situation
- Sample weekly schedule if applicable
- Exercise selection guidance
- Progression strategy
- Recovery recommendations
- Any warnings or modifications needed
```

**User's actual question:** [PASTE USER'S GYM QUESTION HERE]

---

## 📖 **Available Reference Documents**

### **references/splitting-guide.md**
Comprehensive workout split guide covering:
- 7+ popular splits (Full Body, Upper/Lower, PPL, Bro-Split, hybrids)
- Selection matrix matching splits to training days, experience, and goals
- Sample weekly schedules for each split
- Progression strategies and auto-regulation tips

### **references/exercise-database.md**
Curated exercise database covering:
- Compound movements (squat, deadlift, bench press, overhead press, rows)
- Accessory exercises (curls, extensions, raises, flyes)
- Proper form cues and common mistakes
- Muscle groups targeted
- Equipment variations (barbell, dumbbell, machine)
- Beginner-friendly vs advanced variations

### **references/principles.md**
Training fundamentals:
- Progressive overload methods
- Periodization models
- RPE and auto-regulation
- Volume and intensity guidelines
- Frequency recommendations

### **references/goal-guides.md**
Goal-specific programming:
- Hypertrophy-focused routines
- Strength-focused programs
- Fat loss training approaches
- Athletic performance training
- Maintenance guidelines

### **references/recovery-best-practices.md**
Recovery optimization:
- Sleep requirements and quality tips
- Protein intake recommendations
- Deload week protocols
- Active recovery methods
- Injury prevention strategies

### **references/injury-substitutions.md**
Exercise substitutions for common injuries:
- Shoulder injury substitutions
- Lower back modifications
- Knee-friendly alternatives
- Wrist-safe variations
- Mobility work for lifters

### **references/experience-levels.md**
Level-appropriate guidance:
- Beginner: Focus on form, consistency, base building
- Intermediate: Progressive overload, program structure
- Advanced: Advanced techniques, specialization, peak training

### **references/prompt-template.md**
Standardized prompt format ensuring consistent, high-quality AI responses.

---

## 📊 **Data Files (Machine-Readable)**

### **data/exercise-catalog.json**
Structured catalog of exercises with:
- Name and primary muscle target
- Secondary muscles engaged
- Equipment required
- Difficulty level
- Form cues
- Common mistakes
- Variations

### **data/split-matrix.json**
Lookup table:
```json
{
  "3_days": {"beginner": "full_body", "intermediate": "upper_lower", "advanced": "ppl"},
  "4_days": {"beginner": "upper_lower", "intermediate": "upper_lower", "advanced": "ppl"},
  "5_days": {"intermediate": "ppl_plus", "advanced": "ppl_six"},
  "6_days": {"advanced": "ppl_six_or_bro"}
}
```

### **data/goal-profiles.json**
Goal-based profiles:
```json
{
  "hypertrophy": {"optimal_split": "ppl_or_upper_lower", "optimal_volume": "10-20 sets/muscle/week", "optimal_frequency": "2-3x/week"},
  "strength": {"optimal_split": "full_body_or_upper_lower", "optimal_volume": "3-5 sets/5-8 reps", "optimal_frequency": "3x/week"},
  "fat_loss": {"optimal_split": "full_body_or_upper_lower_circuit", "optimal_volume": "moderate-high", "optimal_frequency": "3-5x/week"}
}
```

---

## 🛠️ **Tools (Optional)**

### **tools/query_gym_knowledge.py**
Helper script for AI assistants to quickly query the knowledge base:

```python
#!/usr/bin/env python3
"""Query the Gym Knowledge Skill from AI assistants."""

import json
import sys
from pathlib import Path

# Load knowledge base
def load_knowledge():
    base = Path(__file__).parent.parent / "references"
    knowledge = {}
    
    # Load all .md files in references
    for f in base.glob("*.md"):
        knowledge[f.stem] = f.read_text()
    
    return knowledge

def query_splitting(knowledge, training_days, experience, goal):
    """Query splitting guidance from the knowledge base."""
    splitting = knowledge.get("splitting-guide", "")
    # Simple keyword-based extraction
    # In production, this would be more sophisticated
    return splitting

def main():
    if len(sys.argv) < 2:
        print("Usage: python query_gym_knowledge.py <question>")
        sys.exit(1)
    
    question = " ".join(sys.argv[1:])
    knowledge = load_knowledge()
    
    # Basic query routing
    if any(word in question.lower() for word in ["split", "days", "week", "schedule"]):
        result = query_splitting(knowledge, ...)
    elif any(word in question.lower() for word in ["exercise", "form", "technique"]):
        result = knowledge.get("exercise-database", "")
    else:
        result = " consult the full knowledge base for your specific question"
    
    print(result)

if __name__ == "__main__":
    main()
```

---

## 📈 **Skill Discovery & AI Integration**

### **How AI Assistants Find This Skill**

1. **Claude Code / Agent Skills**: Copy skill folder to `~/.gemini/skills/gym-knowledge` or `~/.agents/skills/`
2. **Direct Reference**: AI reads `SKILL.md` to understand available knowledge
3. **Prompt Injection**: Users include the prompt template in their queries
4. **Tool Access**: Assistants can call the query script for structured data

### **Skill Triggers**

The skill triggers on gym-related questions including:
- "gym", "workout", "training", "lifting", "fitness"
- "split", "routine", "program", "exercise"
- "hypertrophy", "strength", "gain", "lose weight"
- "form", "technique", "how to"
- "injury", "rehab", "substitute"
- "beginner", "intermediate", "advanced"
- "4 days", "3 days", "6 days", "weekly schedule"

### **Example AI Interaction**

**User**: "I can train 4 days per week, I'm intermediate level, and my goal is hypertrophy. What's the best split for me?"

**AI** (using this skill):
> Based on the Gym Knowledge Skill's selection matrix, for 4 days/week intermediate hypertrophy the optimal split is **Upper/Lower**. Here's why...

> **Sample Schedule**:
> - Monday: Upper (bench, rows, pull-ups, shoulders)
> - Tuesday: Lower (squat, deadlift, lunges, calves)
> - Wednesday: Rest or active recovery
> - Thursday: Upper (variations, accessories)
> - Friday: Lower (variations, accessories)
> - Weekend: Rest

> **Exercise Selection Guidance**:
> - Focus on compound movements: bench press, rows, overhead press, squats
> - Add 2-3 accessory exercises per session (bicep curls, tricep extensions, lateral raises)
> - Target 10-20 sets per muscle group per week

> **Progression Strategy**:
> - Week 1-4: Establish baseline weights at RPE 7
> - Week 5-8: Increase weight 5% or add 1-2 reps per set
> - Deload week every 8 weeks (reduce volume by 50%)

> **Recovery Recommendations**:
> - Protein intake: 1.6-2.2g per kg bodyweight
> - Sleep: 7-9 hours nightly
> - Deload week every 8-12 weeks
> - Monitor RPE - stop sets 1-2 reps before failure

> **Key Considerations**:
> - Form over weight (especially for squats and deadlifts)
> - Warm-up properly (5-10 minutes dynamic stretching)
> - Stop if you experience sharp pain (not just muscle fatigue)
> - This is a general guide - individual response may vary

---

## 📜 **License & Attribution**

- **Skill text, structure, and organization**: MIT License (free to use and modify)
- **Exercise descriptions and form cues**: Educational reference only
- **All knowledge**: Based on established fitness literature and expert consensus
- **Medical disclaimer**: Consult healthcare provider before starting any new exercise program

**Contributions welcome**: New exercise entries, additional splitting scenarios, goal-specific routines, injury substitution additions, improved organization.

*Last updated: 2026. Skill designed for AI assistants and agents with knowledge retrieval capabilities.*