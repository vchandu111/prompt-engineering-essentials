# What is Prompt Engineering?

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Define prompt engineering | Understand what prompt engineering means in simple terms |
| 2 | Compare vague vs detailed prompts | See the difference between unclear and clear prompts |
| 3 | Learn basic prompt structure | Understand the three key components: instruction + context + constraints |

## 1. Introduction

**Prompt engineering** is the practice of designing and refining the text you send to an AI model to get the best possible response. Think of it as learning a new language—the language that AI understands best.

If you've ever asked ChatGPT something and gotten a response that was "close but not quite right," you've experienced the need for prompt engineering. Maybe the answer was too long, too technical, or missing important details. Prompt engineering is how you fix that.

**Why does this matter?** Because the same AI model can give you wildly different answers depending on how you ask. A vague question gets a vague answer. A detailed, well-structured question gets a detailed, well-structured answer.

In the world of AI, prompt engineering is becoming as important as knowing how to use a search engine effectively. It's the difference between getting generic information and getting exactly what you need.

## 2. Deep-Dive Explanation

### The Definition

**Prompt engineering** is the art and science of crafting instructions (prompts) that guide AI models to produce desired outputs. It's about:
- Knowing what information to include
- Understanding how to structure your request
- Learning what details help the AI understand your intent

### Vague vs Detailed Prompts

Let's see the difference with a simple example:

**Vague Prompt:**
```
Write something about dogs.
```

What's wrong with this? The AI doesn't know:
- What format you want (essay? poem? list?)
- Who the audience is (kids? adults? veterinarians?)
- How long it should be (one sentence? 1000 words?)
- What tone to use (funny? serious? educational?)
- What specific aspect of dogs (training? breeds? health?)

**Detailed Prompt:**
```
Write a 300-word informative article about dog training for first-time dog owners. 
Use a friendly, encouraging tone. Include 5 practical tips for basic obedience training. 
Format as a blog post with a clear introduction, body, and conclusion.
```

Now the AI knows:
- **Format:** Blog post article
- **Length:** 300 words
- **Audience:** First-time dog owners
- **Topic:** Dog training, specifically basic obedience
- **Tone:** Friendly and encouraging
- **Structure:** Introduction, body with 5 tips, conclusion

The detailed prompt gives the AI a clear roadmap to follow.

### Basic Prompt Structure

Every good prompt has three main components:

#### 1. Instruction (What to Do)
This is the core action you want the AI to perform.

Examples:
- "Write a story about..."
- "Explain how..."
- "Create a list of..."
- "Summarize the following..."

#### 2. Context (Background Information)
This helps the AI understand the situation, audience, and purpose.

Examples:
- "For a 10-year-old learning science..."
- "As a marketing professional writing for social media..."
- "In the context of a business meeting..."

#### 3. Constraints (Limits and Requirements)
These set boundaries and specify format, length, style, etc.

Examples:
- "Keep it under 200 words"
- "Use bullet points"
- "Write in a professional tone"
- "Include 3 examples"

### Visualizing Prompt Structure

Here's how these components work together:

```
┌─────────────────────────────────────────┐
│           YOUR PROMPT                   │
├─────────────────────────────────────────┤
│  INSTRUCTION: What to do                │
│  "Write a blog post about..."           │
├─────────────────────────────────────────┤
│  CONTEXT: Who, what, why                │
│  "for small business owners who..."     │
├─────────────────────────────────────────┤
│  CONSTRAINTS: Format, length, style     │
│  "300 words, friendly tone, 5 tips"     │
└─────────────────────────────────────────┘
           ↓
    AI PROCESSES
           ↓
    GENERATES OUTPUT
```

### Why Structure Matters

Think of building a house:
- **Instruction** = "Build a house" (the goal)
- **Context** = "For a family of four in a suburban area" (the situation)
- **Constraints** = "3 bedrooms, 2 bathrooms, modern style" (the specifications)

Without all three, you might get a house, but it might not be what you need. The same is true for prompts.

## 3. Examples

### Example 1: Writing Task

**Vague Prompt:**
```
Write about time management.
```

**Analysis:**
- ❌ No instruction about format (essay? list? story?)
- ❌ No context (who is this for? why?)
- ❌ No constraints (length? tone? style?)

**Better Prompt:**
```
[INSTRUCTION] Write a short guide about time management
[CONTEXT] for college students who struggle with balancing classes, part-time work, and social life
[CONSTRAINTS] Format as a numbered list with 7 practical tips. Use a conversational, encouraging tone. Keep each tip under 50 words.
```

**Why it's better:**
- ✅ Clear instruction: "Write a short guide"
- ✅ Specific context: "college students" with their challenges
- ✅ Clear constraints: numbered list, 7 tips, conversational tone, word limits

---

### Example 2: Explanation Task

**Vague Prompt:**
```
Explain machine learning.
```

**Analysis:**
- ❌ No instruction about depth or approach
- ❌ No context about the audience's knowledge level
- ❌ No constraints about length or style

**Better Prompt:**
```
[INSTRUCTION] Explain what machine learning is
[CONTEXT] to someone who has never heard of it before, using everyday analogies
[CONSTRAINTS] Keep it under 150 words. Use simple language. Include one real-world example that most people can relate to.
```

**Why it's better:**
- ✅ Clear instruction: "Explain what machine learning is"
- ✅ Specific context: complete beginners, needs analogies
- ✅ Clear constraints: word limit, simple language, example required

---

### Example 3: Creative Task

**Vague Prompt:**
```
Create a story.
```

**Analysis:**
- ❌ No instruction about genre or theme
- ❌ No context about audience or purpose
- ❌ No constraints about length or style

**Better Prompt:**
```
[INSTRUCTION] Write a short story
[CONTEXT] for children aged 6-8 about a curious cat who learns the value of friendship
[CONSTRAINTS] Keep it under 500 words. Use simple vocabulary. Include dialogue between at least 2 characters. End with a positive message.
```

**Why it's better:**
- ✅ Clear instruction: "Write a short story"
- ✅ Specific context: children 6-8, theme about friendship
- ✅ Clear constraints: word limit, vocabulary level, dialogue requirement, positive ending

---

### Example 4: Analysis Task

**Vague Prompt:**
```
Analyze this data.
```

**Analysis:**
- ❌ No instruction about what kind of analysis
- ❌ No context about what the data represents
- ❌ No constraints about format or depth

**Better Prompt:**
```
[INSTRUCTION] Analyze the following sales data and provide insights
[CONTEXT] The data shows monthly sales for a small online store over the past year. The owner wants to understand trends and identify the best-performing months.
[CONSTRAINTS] Format your response as: (1) a brief summary, (2) 3 key findings with numbers, (3) 2 actionable recommendations. Use bullet points.
```

**Why it's better:**
- ✅ Clear instruction: "Analyze and provide insights"
- ✅ Specific context: sales data, small online store, owner's goal
- ✅ Clear constraints: structured format with specific sections, bullet points

---

### Example 5: Comparison Task

**Vague Prompt:**
```
Compare these two things.
```

**Analysis:**
- ❌ No instruction about what to compare
- ❌ No context about why the comparison matters
- ❌ No constraints about format or depth

**Better Prompt:**
```
[INSTRUCTION] Compare remote work vs office work
[CONTEXT] for someone considering a career change and trying to decide which work style suits them better
[CONSTRAINTS] Create a comparison table with 5 aspects (productivity, work-life balance, social interaction, costs, flexibility). For each aspect, list one advantage and one disadvantage for both options. Keep descriptions brief (1-2 sentences each).
```

**Why it's better:**
- ✅ Clear instruction: "Compare remote work vs office work"
- ✅ Specific context: someone making a career decision
- ✅ Clear constraints: table format, 5 aspects, specific structure, length limits

## 4. Summary / Key Takeaways

- **Prompt engineering is crafting instructions** that guide AI to produce the outputs you want
- **Vague prompts get vague answers**—the less specific you are, the more the AI has to guess
- **Detailed prompts get detailed answers**—providing context and constraints helps the AI understand exactly what you need
- **Every good prompt has three parts:** Instruction (what to do), Context (background info), and Constraints (limits/format)
- **Structure matters:** Organizing your prompt with clear instruction, context, and constraints makes it easier for the AI to follow
- **Small additions make big differences:** Adding a few details (audience, length, tone) can dramatically improve the output
- **Think before you prompt:** Consider what you really want, who it's for, and what format would be most useful
- **Practice makes perfect:** The more you practice structuring prompts, the better your results will be

