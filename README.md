# Gym Knowledge Skill

A comprehensive, indexed knowledge base for gym/workout questions that AI assistants can query to provide accurate fitness guidance.

## 📚 What This Skill Provides

This skill gives AI assistants access to a structured, searchable gym knowledge base covering:

- **Workout day splitting strategies** (Full Body, Upper/Lower, PPL, Bro-Split, hybrids)
- **Exercise databases** with muscles targeted, proper form, and variations
- **Training principles** (progressive overload, periodization, autoregulation)
- **Goal-specific routines** (strength, hypertrophy, fat loss, maintenance, athletic performance)
- **Recovery and best practices** (nutrition, sleep, deloads, injury prevention)
- **Experience-level guidance** (beginner, intermediate, advanced)

## 🔍 How AI Assistants Can Use This Skill

### **Query Examples**

> "I can train 4 days/week, I'm intermediate, goal is hypertrophy - what split should I use?"
> "What are the best compound exercises for chest development with proper form?"
> "Design a beginner full-body routine 3 days/week with 45-minute sessions"
> "How should I structure progressive overload for deadlifts?"
> "I have a shoulder injury - what exercises should I avoid and substitute?"

### **Supported Query Topics**

| Category | Example Queries |
|----------|-----------------|
| **Splitting** | "4 days/week intermediate hypertrophy split", "upper lower vs push pull legs for natural trainees" |
| **Exercises** | "best quad exercises for knee health", "proper squat depth and form cues", "dumbbell vs barbell row comparison" |
| **Programming** | "5x5 intermediate routine", "German Volume Training structure", "PPL weekly progression" |
| **Nutrition/Recovery** | "protein intake for muscle gain", "deload week schedule", "sleep optimization for lifters" |
| **Injury/Rehab** | "exercises for rotator cuff rehab", "squat alternatives for back pain", "warm-up routines for lifting" |

## 📁 Skill Structure

```
gym-knowledge/
├── SKILL.md                    # This file - skill description and usage (short: when to use, safety, which reference)
├── README.md                   # This file - overview, structure, and detailed prompt template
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
```

## 📄 **Standardized Prompt Template (Complete)**

Copy this prompt and give it to any AI assistant for consistent, high-quality answers:

```
You are a fitness expert with access to a comprehensive Gym Knowledge Skill. The knowledge base covers six major categories:

1. WORKOUT SPLITTING - Selection matrix matching splits to training days, experience, and goals. Sample weekly schedules for each split type. Progression strategies and auto-regulation tips.

2. EXERCISE DATABASE - Curated exercise database with primary/secondary muscles targeted, proper form cues, common mistakes, equipment requirements, difficulty levels, rep ranges, and variations (barbell, dumbbell, machine, bodyweight).

3. TRAINING PRINCIPLES - Progressive overload methods (weight, reps, sets, rest, frequency). Periodization models (linear, undulating, block). RPE and auto-regulation guidelines. Volume guidelines (sets per muscle per week by goal). Intensity zones (%1RM by rep range).

4. GOAL-SPECIFIC PROGRAMMING - Hypertrophy (10-20 sets/muscle/week, 6-12 reps, 65-80% 1RM). Strength (5-8 sets/muscle/week, 1-6 reps, 80-100% 1RM). Fat loss (maintain muscle in deficit, moderate-high volume, 30-60s rest). Maintenance (3-8 sets/muscle/week, sustainable volume). Athletic performance (sport-specific, power development).

5. RECOVERY BEST PRACTICES - Sleep optimization (7-9 hours, hygiene, tracking). Nutrition (protein 1.6-2.5g/kg, carb timing, hydration 35ml/kg). Deload protocols (every 8-12 weeks, 50% volume reduction). Active recovery (light cardio, foam rolling, stretching). Injury prevention (warm-up, mobility, form cues).

6. EXPERIENCE LEVEL GUIDANCE - Beginner (0-6 months): 3 days/week full body, form focus, newbie gains. Intermediate (6-18 months): 4-5 days/week upper/lower or PPL, progressive overload, deload every 6-8 weeks. Advanced (18+ months): 5-6 days/week specialized splits, advanced progression methods, block periodization.

Please provide a comprehensive answer addressing ALL of the following for the user's specific situation:

A) OPTIMAL SPLIT: Based on their training days/week, experience level, and primary goal, what is the best workout split?

B) SAMPLE WEEKLY SCHEDULE: Provide a concrete 7-day schedule showing which days train which muscle groups, with rest/active recovery days clearly marked.

C) EXERCISE SELECTION: Recommend specific exercises for their goal and experience level, including form cues and rep ranges.

D) PROGRESSION STRATEGY: How should they progress over the first 4-8 weeks? Include progressive overload methods (double progression, autoregulation, deload timing).

E) RECOVERY RECOMMENDATIONS: Sleep, nutrition (protein intake), deload schedule, any injury considerations or exercise modifications needed.

F) KEY CONSIDERATIONS/WARNINGS: Any red flags, form priorities, or important notes specific to their situation.

G) BEGINNER MODIFICATIONS: If beginner, what should they focus on first? If intermediate/advanced, what advanced considerations apply?

H) TIMELINE EXPECTATIONS: Realistic timeframe for seeing results (strength vs muscle vs fat loss adaptations).

---

User's specific situation and question: [PASTE USER'S ACTUAL QUESTION HERE]
```

## **Prompt Variation Examples**

### **Variation 1: Quick Query (abbreviated)**
```
You have Gym Knowledge Skill access. Quick question: "I train 3 days/week, beginner, goal is strength - what split?"

Please answer with:
- Optimal split
- Sample 3-day schedule
- 2 key exercises with form cues
- Progression approach for first 4 weeks
```

### **Variation 2: Injury Modification**
```
You have Gym Knowledge Skill access with injury-substitutions reference. Question: "I have shoulder pain during overhead press, what can I substitute and how should I modify my upper body day?"

Please answer with:
- Shoulder-safe substitutions
- Modified upper body routine
- Form cues for substitutions
- When to return to original exercise
```

### **Variation 3: Goal-Specific**
```
You have Gym Knowledge Skill access with goal-guides reference. Question: "I want to lose fat while maintaining muscle, I can train 4 days/week, intermediate level. What should I do?"

Please answer with:
- Optimal split for fat loss + muscle retention
- Sample 4-day schedule
- Exercise selection and rep ranges
- Nutrition guidelines (protein, calorie deficit)
- Cardio recommendations
- Progression/maintenance strategy
```

### **Variation 4: Program Design from Scratch**
```
You have full Gym Knowledge Skill access. Design a complete 12-week program for me.

Please include:
- Training split and rationale
- Weekly schedule (which days which muscle groups)
- Exercise list with sets, reps, RPE targets for each week
- Progressive overload plan across 12 weeks
- Deload weeks placement
- Goal-specific focus (as specified by user below)
- Recovery recommendations
- Expected adaptations timeline

User's goal specification: [WHAT IS THEIR GOAL: hypertrophy/strength/fat loss/maintenance/athletic performance]
```

## **Query Routing Guide for AI Assistants**

| User Question Keywords | Route To Knowledge Area | Key Reference Files |
|------------------------|------------------------|---------------------|
| "split", "days per week", "schedule", "upper lower", "PPL" | splitting-guide.md | splitting-guide.md |
| "exercise", "form", "technique", "which exercise", "muscle target" | exercise-database.md | exercise-database.md |
| "progressive overload", "RPE", "sets per week", "periodization" | principles.md | principles.md |
| "hypertrophy", "strength", "fat loss", "gain muscle", "recomposition" | goal-guides.md | goal-guides.md |
| "sleep", "protein", "deload", "recovery", "injury" | recovery-best-practices.md | recovery-best-practices.md |
| "beginner", "intermediate", "advanced", "how long", "new to gym" | experience-levels.md | experience-levels.md |
| "shoulder pain", "knee pain", "back injury", "substitute", "modify" | injury-substitutions.md | injury-substitutions.md |

## **AI Response Quality Checklist**

**Must include in response (checklist):**
- [] User's situation acknowledged (training days, experience, goal)
- [] Specific, actionable answer provided
- [] Relevant knowledge from indexed base referenced
- [] Split recommendation with rationale
- [] Sample schedule provided
- [] Exercise selection with form cues
- [] Progression strategy outlined
- [] Recovery/nutrition recommendations included
- [] Any warnings/modifications for their situation
- [] Realistic timeline expectations
- [] Beginner/intermediate/advanced considerations addressed

**Optional but valuable:**
- [] Personal preference considerations (equipment access, training location)
- [] Optional advanced techniques if appropriate
- [] Tracking suggestions (workout log, RPE monitoring)
- [] When to reassess/change approach
- [] Additional resources if user wants to dive deeper

## 🛡️ Security

**No security keys, tokens, or secrets are included in this repository.** This is a pure knowledge skill for AI assistants.

## 📄 License

- **Skill text, structure, and organization**: MIT License (free to use and modify)
- **Exercise descriptions and form cues**: Educational reference only
- **All knowledge**: Based on established fitness literature and expert consensus

**Medical disclaimer**: Consult healthcare provider before starting any new exercise program.

## 🤝 Contributions

Contributions welcome: New exercise entries, additional splitting scenarios, goal-specific routines, injury substitution additions, improved organization.

*Last updated: 2026.*