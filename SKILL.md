---
name: gym-knowledge
description: Use for gym and workout questions: splits, exercise form, programming, recovery, nutrition and injury substitutions.
---

# Gym Knowledge Skill

A comprehensive, indexed knowledge base for gym/workout questions that AI assistants can query.

## **When to Use This Skill**

Use this skill for gym-related fitness questions including:
- Workout day splitting strategies (Full Body, Upper/Lower, PPL, Bro-Split, hybrids)
- Exercise form and technique guidance
- Training program design and periodization
- Recovery and best practices (nutrition, sleep, deloads)
- Injury substitutions and modifications
- Goal-specific routines (strength, hypertrophy, fat loss, maintenance, athletic performance)

**Do not use this for medical advice.** Consult a healthcare provider before starting any new exercise program, especially with pre-existing conditions or injuries.

## **Safety Rules**

- **Always consult a doctor or physiotherapist** for persistent pain, diagnosed injuries, or before starting a new routine
- **Stop exercise immediately** if you experience sharp or worsening joint pain (muscle fatigue is different from joint pain)
- **Never use exercise substitutions as a substitute for professional medical advice**
- **Track substitutions** and monitor if they resolve your issue
- **Prioritize form over weight** in all exercises
- **Warm up properly** (5-10 minutes dynamic stretching) before working sets
- **Listen to your body** - distinguish between good training fatigue and bad pain

**For injury-related questions**, read `references/injury-substitutions.md` first, then consult a medical professional if pain persists.

## **Where to Find This Skill**

Copy this skill folder to your AI assistant's skills directory:
- **Claude Code**: `~/.claude/skills/gym-knowledge`
- **Gemini CLI**: `~/.gemini/skills/gym-knowledge`
- **Agents CLI**: `~/.agents/skills/gym-knowledge`


## **Which Reference File to Read**

| Question Type | Read This File |
|--------------|---------------|
| **Workout splitting** (which split, sample schedule) | `references/splitting-guide.md` |
| **Exercise form** (which exercises, muscle targets, cues) | `references/exercise-database.md` |
| **Training principles** (progressive overload, periodization, RPE) | `references/principles.md` |
| **Goal-specific programming** (hypertrophy, strength, fat loss) | `references/goal-guides.md` |
| **Recovery & nutrition** (sleep, protein, deloads) | `references/recovery-best-practices.md` |
| **Injury substitutions** (shoulder, knee, back, etc.) | `references/injury-substitutions.md` |
| **Experience level** (beginner, intermediate, advanced) | `references/experience-levels.md` |
| **Standardized AI prompts** (prompt template format) | `prompt-template.md` |

## **Query Examples (Brief)**

- "I train 3 days/week, beginner, goal is strength - what split?" → Read `splitting-guide.md`
- "What are the best compound exercises for chest with proper form?" → Read `exercise-database.md`
- "How should I structure progressive overload for my routine?" → Read `principles.md`
- "I want to lose fat while maintaining muscle, 4 days/week intermediate" → Read `goal-guides.md` + `recovery-best-practices.md`
- "I have shoulder pain during overhead press, what can I substitute?" → Read `injury-substitutions.md`
- "I'm new to training, what should I focus on first?" → Read `experience-levels.md`

---

**Reference for Gym Knowledge Skill**. For detailed answers, read the appropriate reference file listed above.