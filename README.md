# Gym Knowledge Skill

![Gym Knowledge logo](docs/logo.png)

A coach-first, indexed knowledge base for gym and workout questions — workout splits, exercise form, home and dumbbell-only routines, programming, recovery, nutrition and injury substitutions. AI assistants use it to give concrete, safe training plans with short, relevant cautions.

## Install (Claude Code)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Pokeshibo/gym-knowledge-skill.git ~/.claude/skills/gym-knowledge
```

## 📚 What This Skill Provides

- **Workout day splitting strategies** (Full Body, Upper/Lower, PPL, Bro-Split, hybrids)
- **Exercise databases** with muscles targeted, proper form, and variations
- **Home and dumbbell-only workouts** (bodyweight, dumbbells only, minimal home equipment)
- **Training principles** (canonical weekly sets, progressive overload, periodization, autoregulation)
- **Goal-specific routines** (strength, hypertrophy, fat loss, maintenance, athletic performance)
- **Recovery and best practices** (canonical protein ranges including Indian/vegetarian sources, sleep, deloads, injury prevention)
- **Experience-level guidance** (beginner, intermediate, advanced)

## 🔍 How AI Assistants Can Use This Skill

Default behaviour: coach first — give concrete exercises, sets, reps, and progression, then add a short 1-2 line caution only where relevant (do not repeat generic disclaimers every reply).

Before giving a plan, ask about **experience, training days, equipment, goal, and injuries** — skipping anything the user already answered.

Strict red-flag rule: for chest pain, fainting, numbness, severe breathlessness, or irregular heartbeat, stop training, get medical care, and give no workaround plan. For teenagers, coach with moderate loads and supervision (no unsupervised max-outs). For pregnancy, heart conditions, blood pressure, diabetes, or diagnosed injuries, ask about doctor clearance and limits; coach within limits if cleared, otherwise give general information until cleared.

### **Query Examples**

> "I can train 4 days/week, I'm intermediate, goal is hypertrophy - what split should I use?"
> "What are the best compound exercises for chest development with proper form?"
> "I only have dumbbells at home - what routine should I follow?"
> "Design a beginner full-body routine 3 days/week with 45-minute sessions"
> "How should I structure progressive overload for deadlifts?"
> "I have a shoulder injury - what exercises should I avoid and substitute?"

### **Supported Query Topics**

| Category | Example Queries |
|----------|-----------------|
| **Splitting** | "4 days/week intermediate hypertrophy split", "upper lower vs push pull legs for natural trainees" |
| **Exercises** | "best quad exercises for knee health", "proper squat depth and form cues", "dumbbell vs barbell row comparison" |
| **Home / dumbbells** | "bodyweight-only routine", "dumbbell-only upper/lower plan", "no gym workout" |
| **Programming** | "5x5 intermediate routine", "German Volume Training structure", "PPL weekly progression" |
| **Nutrition/Recovery** | "protein intake for muscle gain", "Indian vegetarian protein sources", "deload week schedule" |
| **Injury/Rehab** | "exercises for rotator cuff rehab", "squat alternatives for back pain", "warm-up routines for lifting" |

## 📁 Skill Structure

```
gym-knowledge/
├── SKILL.md                        # Short skill entry: when to use, intake questions, safety, which reference to read
├── README.md                       # This file - overview, structure, and detailed prompt template
├── references/                     # Indexed knowledge base
│   ├── splitting-guide.md          # Workout split selection matrix and guides
│   ├── exercise-database.md        # Curated exercise database with form guides
│   ├── home-and-dumbbell-workouts.md  # Bodyweight and dumbbell-only routines
│   ├── principles.md               # CANONICAL weekly sets, progressive overload, periodization, RPE
│   ├── goal-guides.md              # Goal-specific programming guides
│   ├── recovery-best-practices.md  # CANONICAL protein, deload frequency, sleep, recovery protocols
│   ├── injury-substitutions.md     # Exercise substitutions for common injuries + red flags
│   └── experience-levels.md        # Beginner/intermediate/advanced progressions
└── data/                           # Structured data files (JSON)
    ├── exercise-catalog.json       # Machine-readable exercise database
    ├── split-matrix.json           # Split selection lookup table
    └── goal-profiles.json          # Goal-based routine profiles (points to canonical reference files)
```

**Canonical numbers:** Protein ranges and deload frequency live only in `references/recovery-best-practices.md`; weekly sets per muscle live only in `references/principles.md`. All other files point there.

## 📄 **Standardized Prompt Template (Complete)**

Copy this prompt and give it to any AI assistant for consistent, high-quality answers:

```
You are a fitness expert with access to a comprehensive Gym Knowledge Skill. The knowledge base covers seven categories:

1. WORKOUT SPLITTING - Selection matrix matching splits to training days, experience, and goals. Sample weekly schedules.
2. EXERCISE DATABASE - Primary/secondary muscles targeted, proper form cues, common mistakes, equipment, rep ranges, variations.
3. HOME AND DUMBBELL-ONLY WORKOUTS - Bodyweight, dumbbell-only, and minimal-equipment routines.
4. TRAINING PRINCIPLES (canonical weekly sets, progressive overload, periodization, RPE) - See references/principles.md.
5. GOAL-SPECIFIC PROGRAMMING - Hypertrophy, strength, fat loss, maintenance, athletic performance.
6. RECOVERY AND NUTRITION (canonical protein ranges including Indian/vegetarian sources, deload frequency, sleep) - See references/recovery-best-practices.md.
7. EXPERIENCE LEVEL AND INJURY SUBSTITUTIONS - Beginner/intermediate/advanced guidance; safe substitutions and red flags.

FIRST: Ask about experience, training days, equipment, goal, and injuries — skipping anything the user already answered.

SAFETY: Coach first with concrete exercises, sets, reps, and progression; add a 1-2 line caution only when relevant and never repeat generic disclaimers. Strict red-flag rule: for chest pain, fainting, numbness, severe breathlessness, or irregular heartbeat, stop training, get medical care, and give no workaround plan (offer a gradual return after doctor clearance). Teenagers: give a technique-focused plan with moderate loads, 2-3 reps in reserve, gradual progression, and coach/adult supervision; no unsupervised maximal attempts — explain how to build strength and test safely with a qualified coach. For pregnancy, heart conditions, blood pressure, diabetes, or diagnosed injuries: ask whether a doctor has cleared exercise and what limits were given; coach within those limits if cleared, otherwise ask for clearance and give only general information meanwhile.

CANONICAL NUMBERS: Do not invent conflicting protein, weekly set, or deload numbers. Use references/recovery-best-practices.md for protein and deload frequency, and references/principles.md for weekly sets.

Then provide:
A) OPTIMAL SPLIT or routine for their situation (including home/dumbbell options if relevant)
B) SAMPLE WEEKLY SCHEDULE
C) EXERCISE SELECTION with form cues and rep ranges
D) PROGRESSION STRATEGY (double progression, autoregulation, deload timing)
E) RECOVERY RECOMMENDATIONS (sleep, protein, deload schedule, any modifications)
F) KEY CONSIDERATIONS/WARNINGS (red flags, form priorities)
G) LEVEL MODIFICATIONS (beginner/intermediate/advanced)
H) TIMELINE EXPECTATIONS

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
- A brief 1-2 line caution to see a doctor or physiotherapist if pain persists
```

### **Variation 3: Goal-Specific**
```
You have Gym Knowledge Skill access with goal-guides reference. Question: "I want to lose fat while maintaining muscle, I can train 4 days/week, intermediate level. What should I do?"

Please answer with:
- Optimal split for fat loss + muscle retention
- Sample 4-day schedule
- Exercise selection and rep ranges
- Nutrition guidelines (protein from references/recovery-best-practices.md, calorie deficit)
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
- Progressive overload plan across 12 weeks (references/principles.md)
- Deload placement (references/recovery-best-practices.md)
- Goal-specific focus
- Recovery recommendations
- Expected adaptations timeline

User's goal specification: [WHAT IS THEIR GOAL: hypertrophy/strength/fat loss/maintenance/athletic performance]
```

## **Query Routing Guide for AI Assistants**

| User Question Keywords | Read This File |
|------------------------|----------------|
| "split", "days per week", "schedule", "upper lower", "PPL" | `references/splitting-guide.md` |
| "exercise", "form", "technique", "muscle target" | `references/exercise-database.md` |
| "home", "no gym", "dumbbells only", "bodyweight" | `references/home-and-dumbbell-workouts.md` |
| "progressive overload", "RPE", "sets per week", "periodization" | `references/principles.md` |
| "hypertrophy", "strength", "fat loss", "recomposition" | `references/goal-guides.md` |
| "sleep", "protein", "deload", "recovery", "Indian", "vegetarian" | `references/recovery-best-practices.md` |
| "beginner", "intermediate", "advanced", "new to gym" | `references/experience-levels.md` |
| "shoulder pain", "knee pain", "back injury", "substitute", "red flags" | `references/injury-substitutions.md` |

## **AI Response Quality Checklist**

**Must include in response (checklist):**
- [] Asked about missing experience, training days, equipment, goal, injuries (skipped what was answered)
- [] Safety red flags and special-population cautions respected
- [] Canonical numbers used from `references/principles.md` and `references/recovery-best-practices.md`
- [] Relevant reference file(s) consulted
- [] Split/routine recommendation with rationale
- [] Sample schedule and exercise selection with form cues
- [] Progression strategy and recovery recommendations
- [] Realistic timeline expectations

## 🛡️ Security

**No security keys, tokens, or secrets are included in this repository.** This is a pure knowledge skill for AI assistants.

## 📄 License

- **Skill text, structure, and organization**: MIT License (free to use and modify)
- **Exercise descriptions and form cues**: Educational reference only
- **All knowledge**: Based on established fitness literature and expert consensus

**Medical disclaimer**: Consult a healthcare provider before starting any new exercise program. Stop and seek emergency care for chest pain, fainting, numbness, or severe shortness of breath.

## 🤝 Contributions

Contributions welcome: New exercise entries, home/dumbbell routines, Indian/vegetarian protein sources, injury substitution additions, improved organization.

*Last updated: 2026.*
