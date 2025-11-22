# Day 3 — Mini Project

## Project Overview

**Project Name:** Prompt Debugger: Before → After → Reasoning

This mini project gives you hands-on experience taking weak prompts and transforming them using Day 3 techniques. You'll choose a scenario, create multiple versions of prompts (zero-shot, few-shot, chain-of-thought), compare the outputs, and document what changed and why.

**Why this is useful:** In real-world AI usage, you often start with a basic prompt and need to refine it to get better results. This project helps you develop the skills to systematically improve prompts using advanced techniques. You'll see firsthand how chain-of-thought, few-shot examples, and the four principles can transform weak prompts into powerful ones.

---

## Project Requirements

Your completed project should include:

1. **A chosen scenario** that involves a task requiring reasoning, analysis, or specific formatting (e.g., grading answers, summarizing content, providing feedback, analyzing data, etc.)

2. **Three prompt versions:**
   - 1 zero-shot prompt (basic, no examples)
   - 1 improved few-shot prompt (with 2-3 examples)
   - 1 chain-of-thought version (with step-by-step reasoning)

3. **For each prompt version:**
   - The prompt itself
   - The AI's response
   - Brief notes on what the prompt does well and what it lacks

4. **A comprehensive improved version** that combines:
   - Chain-of-thought reasoning
   - Few-shot examples
   - Direction (how to approach)
   - Format specification
   - Role/persona
   - All four principles

5. **Comparison and analysis:**
   - Side-by-side comparison of all outputs
   - What changed between versions and why
   - Which techniques made the biggest difference
   - What you learned about prompt improvement

6. **A reflection section** summarizing:
   - How the different techniques affected the outputs
   - Which techniques were most valuable for your scenario
   - How you'll apply this knowledge going forward
   - What surprised you about the process

7. **Well-organized documentation** that clearly shows the progression from weak to strong prompts

---

## Step-by-Step Instructions

### Step 1: Choose Your Scenario

Pick a scenario that benefits from the Day 3 techniques. Good scenarios involve:
- Reasoning or analysis (benefits from chain-of-thought)
- Specific formats or styles (benefits from few-shot)
- Complex tasks (benefits from direction and role)

**Example scenarios:**
- **Grading/Evaluation:** Grading student answers, evaluating proposals, reviewing content
- **Summarization:** Summarizing articles, meeting notes, or reports in specific formats
- **Feedback:** Providing feedback on writing, code, or work in a particular style
- **Analysis:** Analyzing data, trends, or situations with specific requirements
- **Decision-making:** Comparing options, making recommendations, evaluating choices

**Tip:** Choose something you actually want help with—you'll be more engaged and the results will be more useful.

---

### Step 2: Create Your Initial Zero-Shot Prompt

Start with a basic, zero-shot prompt for your scenario. This should be:
- Functional but not optimized
- Missing examples, chain-of-thought, or specific principles
- A starting point you can improve

**Example:**
```
Grade these student answers about photosynthesis.
```
(Works, but lacks direction, format, examples, and reasoning)

---

### Step 3: Create a Few-Shot Version

Add 2-3 examples to show the AI what you want. Your examples should:
- Demonstrate the format, style, or approach you want
- Be representative of the task
- Show the level of detail or analysis you expect

**Example:**
```
Grade student answers using these examples:

Example 1:
Student Answer: "Photosynthesis is when plants make food using sunlight."
Grade: 7/10
Feedback: Good basic understanding. You correctly identified that plants use 
sunlight to make food. To improve: Mention that plants use water and carbon 
dioxide, and that they produce oxygen as a byproduct.

Example 2:
Student Answer: "I don't really know. Something about plants and the sun?"
Grade: 3/10
Feedback: This shows limited understanding. Photosynthesis is a key process 
where plants convert light energy into chemical energy. Key points to include: 
plants use sunlight, water, and CO2 to create glucose and oxygen.

Now grade these answers: [answers]
```

---

### Step 4: Create a Chain-of-Thought Version

Add step-by-step reasoning to your prompt. This should:
- Ask the AI to show its thinking process
- Break down the task into steps
- Make the reasoning visible

**Example:**
```
Grade these student answers about photosynthesis. Think through your grading 
step by step:
1. Identify what the student got correct
2. Identify what's missing or incorrect
3. Determine the score based on completeness and accuracy
4. Provide specific, constructive feedback
5. Explain your reasoning for the grade

For each answer, show your step-by-step analysis before giving the final grade.
```

---

### Step 5: Create a Comprehensive Version

Combine all techniques into one powerful prompt:
- Chain-of-thought reasoning
- Few-shot examples
- Direction (how to approach)
- Format specification
- Role/persona
- All four principles

**Example:**
```
Act as an experienced biology teacher (ROLE) and grade student answers about 
photosynthesis. 

Think through your grading step by step: (1) Identify correct elements, 
(2) Identify missing or incorrect elements, (3) Determine score based on 
completeness and accuracy, (4) Provide specific feedback, (5) Explain your 
reasoning (DIRECTION + CHAIN-OF-THOUGHT).

Format your response as: For each answer, provide "Analysis" (step-by-step), 
"Score" (X/10), and "Feedback" (2-3 sentences) (FORMAT).

Here are examples of the grading style I want:

Example 1:
[Example showing analysis, score, feedback]

Example 2:
[Example showing analysis, score, feedback]

Now grade these answers: [answers]
```
(Combines all techniques)

---

### Step 6: Test and Compare

Send all four versions to an AI tool:
1. Zero-shot version
2. Few-shot version
3. Chain-of-thought version
4. Comprehensive version

Save all the responses and compare them side-by-side.

---

### Step 7: Document Your Analysis

Create a detailed comparison that includes:

**For each version:**
- What it did well
- What it lacked
- How it compared to other versions

**Overall analysis:**
- Which techniques made the biggest improvements
- What changed between versions and why
- Which combination worked best
- What you learned about prompt improvement

**Reflection:**
- How will you apply these techniques going forward?
- What surprised you about the differences?
- Which techniques are most valuable for your use cases?

---

## Example Interaction / Output

Here's what a section of your project might look like:

### Scenario: Grading Student Answers About Climate Change

#### Version 1: Zero-Shot Prompt

**Prompt:**
```
Grade these student answers about climate change.
```

**AI Response:**
```
Answer 1: 8/10 - Good understanding
Answer 2: 6/10 - Needs improvement
```
(Generic, no reasoning, inconsistent format)

**What it lacks:**
- No examples of grading style
- No step-by-step reasoning
- No format specification
- No role definition
- Inconsistent feedback

---

#### Version 2: Few-Shot Prompt

**Prompt:**
```
Grade student answers using these examples:

Example 1:
Answer: "Climate change is when the Earth gets warmer because of pollution."
Grade: 7/10
Feedback: Good basic understanding. You correctly identified that pollution 
contributes to warming. To improve: Mention greenhouse gases specifically 
and that human activities are the main cause.

Example 2:
Answer: "I think it's about weather changing."
Grade: 4/10
Feedback: This confuses climate with weather. Climate change refers to long-term 
changes in temperature and weather patterns, primarily caused by human activities 
that increase greenhouse gases.

Now grade these answers: [answers]
```

**AI Response:**
```
Answer 1: 8/10
Feedback: Good understanding of the basics. You mentioned key causes. To improve: 
Be more specific about greenhouse gases and their sources.

Answer 2: 6/10
Feedback: Shows some understanding but missing key details about causes and effects.
```
(Better format consistency, but still lacks reasoning)

**Improvement:** Examples helped establish consistent format and feedback style.

---

#### Version 3: Chain-of-Thought Prompt

**Prompt:**
```
Grade these student answers about climate change. Think step by step:
1. What did the student get correct?
2. What's missing or incorrect?
3. What's the score based on completeness?
4. What specific feedback would help them improve?

Show your step-by-step analysis for each answer.
```

**AI Response:**
```
Answer 1:
Step 1: Student correctly identified that climate change involves warming
Step 2: Missing: specific causes (greenhouse gases), human activities, impacts
Step 3: Score: 6/10 (basic understanding, missing key details)
Step 4: Feedback: Good start. Add details about greenhouse gases and how 
human activities contribute.

Answer 2:
[Similar step-by-step analysis]
```
(Shows reasoning, but format could be more consistent)

**Improvement:** Chain-of-thought made the reasoning visible and helped ensure thorough analysis.

---

#### Version 4: Comprehensive Prompt (All Techniques)

**Prompt:**
```
Act as an experienced environmental science teacher and grade student answers 
about climate change.

Think through your grading step by step: (1) Identify correct elements, 
(2) Identify missing/incorrect elements, (3) Determine score (0-10), 
(4) Provide specific feedback, (5) Explain your reasoning.

Format: For each answer, provide:
- Analysis: [step-by-step breakdown]
- Score: X/10
- Feedback: [2-3 sentences with specific guidance]

Examples:
[2-3 examples showing the format and depth]

Now grade these answers: [answers]
```

**AI Response:**
```
Answer 1:
Analysis:
- Correct: Identified warming as key aspect
- Missing: Greenhouse gases, human causes, specific impacts
- Incorrect: None
- Completeness: Partial (about 60%)
Score: 6/10
Feedback: You have a good basic understanding of climate change involving 
warming. To improve, add details about greenhouse gases (like CO2) and how 
human activities (burning fossil fuels, deforestation) contribute. Also 
mention some impacts like sea level rise or extreme weather.

[Similar detailed analysis for other answers]
```
(Comprehensive, consistent, shows reasoning, matches examples)

**Improvement:** Combining all techniques produced the best result: thorough, consistent, and useful.

---

### Comparison Summary

**Zero-shot:** Basic, inconsistent, no reasoning visible
**Few-shot:** Better format consistency, but still lacks reasoning
**Chain-of-thought:** Shows reasoning, but format could be better
**Comprehensive:** Best of all—thorough, consistent, well-structured, shows reasoning

**Key Learnings:**
- Examples established format and style
- Chain-of-thought ensured thorough analysis
- Role helped match expertise level
- Direction provided clear structure
- Combining all techniques produced the best result

---

## Bonus Challenges (Optional)

If you want to go further, try these:

1. **Real-World Application:** Actually use your comprehensive prompt for a real task. Document how well it worked and any adjustments needed.

2. **Technique Isolation:** Create versions that use only one technique at a time to see each one's individual impact.

3. **Iterative Refinement:** Start with zero-shot, then add one technique at a time, documenting how each addition improves the output.

4. **Multiple Scenarios:** Apply the same improvement process to 2-3 different scenarios to see how techniques work across contexts.

---

## Tips & Hints

- **Choose a scenario you care about:** You'll learn more if the task matters to you
- **Start simple:** Begin with a basic zero-shot prompt, then build up
- **Compare side-by-side:** Look at all versions together to see differences clearly
- **Be specific in examples:** Your examples should clearly show what you want
- **Document as you go:** Take notes on what works and what doesn't
- **Think about your scenario:** Which techniques are most valuable for your specific task?
- **Don't skip the reflection:** Understanding what you learned is as important as the outputs

Remember: This project is about learning to systematically improve prompts. There's no "perfect" solution—what matters is understanding how different techniques work and when to use them.

Good luck, and enjoy debugging and improving your prompts!

