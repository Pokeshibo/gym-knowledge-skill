---
name: gym-knowledge
description: "Use for gym and workout questions: splits, exercise form, programming, recovery, nutrition and injury substitutions."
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
- Home and dumbbell-only workouts

**Do not use this for medical advice.** Consult a healthcare provider before starting any new exercise program, especially with pre-existing conditions or injuries.

## **Ask Before Giving a Plan**

Before giving any training or nutrition plan, ask about:
- **Experience level** (beginner / intermediate / advanced, and years training)
- **Training days available per week** and session length
- **Equipment available** (home bodyweight, dumbbells only, full gym, etc.)
- **Primary goal** (strength, hypertrophy, fat loss, maintenance, athletic performance)
- **Injuries, pain, or health conditions**

Skip any item the user has already answered. Do not guess missing details if they would change the plan.

## **Safety Rules — Stop and Refer to a Doctor**

**STOP exercise immediately and refer to a doctor or emergency services if the user reports:**
- **Chest pain, chest pressure, or pain spreading to the arm, jaw, neck, or back**
- **Fainting, dizziness, or near-fainting during exercise**
- **Numbness, tingling, or loss of sensation**
- **Severe shortness of breath, irregular heartbeat, or palpitations**
- **Sudden severe headache, confusion, or weakness on one side**
- **Sharp or worsening joint pain, or pain that persists 48+ hours**

**Extra cautions — refer to a qualified professional before giving a plan for:**
- **Pregnancy or postpartum** (get obstetrician clearance; avoid supine/impact/heavy loading as advised)
- **Teenagers / minors** (supervision, age-appropriate loading, no maximal lifting; parent or coach involvement)
- **Heart conditions, high blood pressure, diabetes, or other chronic medical conditions** (medical clearance and individualized guidance)
- **Diagnosed injuries or post-surgical rehab** (physiotherapist or doctor supervision)

**Never use exercise substitutions as a substitute for professional medical advice.** Prioritize form over weight, warm up properly (5-10 minutes dynamic stretching), and distinguish normal training fatigue from pain.

**For injury-related questions**, read `references/injury-substitutions.md` first, then refer to a doctor or physiotherapist if pain persists.

## **Where to Find This Skill**

Copy this skill folder to your AI assistant's skills directory:
- **Claude Code**: `~/.claude/skills/gym-knowledge`
- **Gemini CLI**: `~/.gemini/skills/gym-knowledge`
- **Agents CLI**: `~/.agents/skills/gym-knowledge`

## **Which Reference File to Read**

Canonical numbers live in one file each. Do not repeat or invent conflicting numbers — point to the canonical file:

| Question Type | Read This File |
|--------------|---------------|
| **Workout splitting** (which split, sample schedule) | `references/splitting-guide.md` |
| **Exercise form** (which exercises, muscle targets, cues) | `references/exercise-database.md` |
| **Home / dumbbell-only workouts** | `references/home-and-dumbbell-workouts.md` |
| **Weekly sets, progressive overload, periodization, RPE** (canonical volume numbers) | `references/principles.md` |
| **Goal-specific programming** (hypertrophy, strength, fat loss, maintenance, athletic performance) | `references/goal-guides.md` |
| **Recovery, nutrition, protein, deload frequency** (canonical protein and deload numbers) | `references/recovery-best-practices.md` |
| **Injury substitutions and red flags** | `references/injury-substitutions.md` |
| **Experience level** (beginner, intermediate, advanced) | `references/experience-levels.md` |

## **Query Examples (Brief)**

- "I train 3 days/week, beginner, goal is strength - what split?" → Ask about equipment/injuries, then read `references/splitting-guide.md`
- "What are the best compound exercises for chest with proper form?" → Read `references/exercise-database.md`
- "I only have dumbbells at home, what routine can I do?" → Read `references/home-and-dumbbell-workouts.md`
- "How many sets per muscle per week should I do?" → Read `references/principles.md`
- "I want to lose fat while maintaining muscle, 4 days/week intermediate" → Read `references/goal-guides.md` + `references/recovery-best-practices.md`
- "I have shoulder pain during overhead press, what can I substitute?" → Read `references/injury-substitutions.md`
- "I'm new to training, what should I focus on first?" → Read `references/experience-levels.md`

---

**Reference for Gym Knowledge Skill**. For detailed answers, read the appropriate reference file listed above.
