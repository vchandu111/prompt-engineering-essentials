# Types of AI Prompts

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Identify different prompt types | Learn the four main categories of prompts: instructional, conversational, rule-based, and data-based |
| 2 | Understand when to use each type | Recognize which prompt type works best for different scenarios |
| 3 | Apply prompt types in real-world situations | See practical examples of each type in action |

## 1. Introduction

Just like there are different types of questions you can ask a person (yes/no questions, open-ended questions, requests for lists, etc.), there are different types of prompts you can use with AI. Understanding these types helps you choose the right approach for what you want to accomplish.

Think of it like choosing the right tool for a job. You wouldn't use a hammer to screw in a nail, and you wouldn't use a conversational prompt when you need a structured, rule-based response. Each prompt type has its strengths and is suited for different situations.

In this lesson, we'll explore four main types of prompts:
- **Instructional prompts:** Direct commands that tell the AI what to do
- **Conversational prompts:** Natural, back-and-forth interactions
- **Rule-based prompts:** Prompts that set up guidelines and constraints
- **Data-based prompts:** Prompts that work with structured input data

By the end, you'll be able to recognize these types and choose the right one for your needs.

## 2. Deep-Dive Explanation

### Instructional Prompts

**What they are:** Instructional prompts give direct, clear instructions. They tell the AI exactly what action to perform.

**Characteristics:**
- Start with action verbs: "Write," "Create," "Explain," "Summarize," "List"
- Are straightforward and direct
- Focus on a single, clear task
- Often include specific requirements

**When to use them:**
- When you need a specific output (an essay, a list, code, etc.)
- When you want clear, actionable results
- When you're not looking for a conversation, just a result

**Example structure:**
```
[Action verb] + [What to create] + [Requirements]
```

---

### Conversational Prompts

**What they are:** Conversational prompts mimic natural human conversation. They're more open-ended and invite back-and-forth interaction.

**Characteristics:**
- Sound like talking to a friend or colleague
- Often include questions
- Invite discussion and exploration
- Can lead to follow-up questions

**When to use them:**
- When you want to explore a topic together
- When you need clarification or want to discuss options
- When you're brainstorming or problem-solving collaboratively
- When you want the AI to ask you questions

**Example structure:**
```
[Question or statement] + [Invitation to discuss/explore]
```

---

### Rule-Based Prompts

**What they are:** Rule-based prompts establish guidelines, constraints, and rules that the AI must follow throughout its response.

**Characteristics:**
- Define clear rules and boundaries
- Set up constraints (format, length, style, etc.)
- Create a framework for the AI to work within
- Often use "if-then" logic or conditional statements

**When to use them:**
- When you need consistent formatting or structure
- When you want to enforce specific guidelines
- When creating templates or standardized outputs
- When you need the AI to follow a specific process

**Example structure:**
```
[Rules/Guidelines] + [Constraints] + [Expected format]
```

---

### Data-Based Prompts

**What they are:** Data-based prompts provide structured input data (lists, tables, bullet points) and ask the AI to process, analyze, or transform that data.

**Characteristics:**
- Include structured input (lists, tables, JSON, etc.)
- Ask the AI to work with provided data
- Focus on processing or transforming information
- Often result in organized, structured outputs

**When to use them:**
- When you have data that needs processing
- When you want the AI to analyze or organize information
- When you need to transform data from one format to another
- When working with structured information (budgets, schedules, lists, etc.)

**Example structure:**
```
[Data input] + [What to do with the data] + [Output format]
```

---

### Visual Comparison

```
INSTRUCTIONAL
"Write a 500-word blog post about remote work."

CONVERSATIONAL
"What are your thoughts on remote work? I'm trying to decide if it's right for my team."

RULE-BASED
"Create a blog post following these rules: 
- Must be exactly 500 words
- Use a friendly, professional tone
- Include 3 main points
- End with a call-to-action"

DATA-BASED
"Here's a list of remote work benefits:
- Better work-life balance
- Reduced commute time
- Increased flexibility
Create a blog post using this data, formatted as a numbered list with explanations."
```

## 3. Examples

### Example 1: Instructional Prompt

**Prompt:**
```
Write a 300-word article explaining the basics of photosynthesis. 
Use simple language suitable for middle school students. 
Include an introduction, three main points, and a conclusion.
```

**Why it's instructional:**
- Starts with action verb: "Write"
- Gives clear, direct instructions
- Specifies exact requirements (300 words, simple language, structure)
- Focuses on a single task: creating an article

**When to use this type:**
- Content creation (articles, emails, social media posts)
- Code generation
- Creating structured documents
- Any task where you need a specific output

---

### Example 2: Conversational Prompt

**Prompt:**
```
I'm thinking about starting a small business, but I'm not sure what kind. 
I have some experience in marketing and I love working with people. 
What do you think would be a good fit? What questions should I consider?
```

**Why it's conversational:**
- Sounds like talking to a friend or advisor
- Invites discussion and exploration
- Asks for the AI's thoughts and opinions
- Opens up a dialogue rather than requesting a single output

**When to use this type:**
- Brainstorming and ideation
- Getting advice or recommendations
- Exploring options and possibilities
- When you want the AI to ask you clarifying questions

---

### Example 3: Rule-Based Prompt

**Prompt:**
```
Create a daily schedule following these rules:
- Work hours: 9 AM to 5 PM
- Must include: 1-hour lunch break, two 15-minute breaks
- No meetings before 10 AM
- All meetings must be 30 or 60 minutes (no 45-minute meetings)
- Format as a time-blocked schedule
- Use 24-hour time format
```

**Why it's rule-based:**
- Establishes clear rules and constraints
- Sets up a framework (work hours, break requirements)
- Defines what's allowed and not allowed
- Creates a structured process to follow

**When to use this type:**
- Creating templates or standardized outputs
- Enforcing specific guidelines or constraints
- When you need consistent formatting
- Setting up processes or workflows

---

### Example 4: Data-Based Prompt

**Prompt:**
```
Here's my monthly budget data:
Income: $5,000
Rent: $1,500
Groceries: $600
Transportation: $300
Entertainment: $200
Savings: $500
Utilities: $150

Analyze this budget and provide:
1. Total expenses
2. Remaining amount after expenses
3. Percentage breakdown by category
4. One recommendation for improvement
Format as a bulleted list with clear sections.
```

**Why it's data-based:**
- Provides structured input data (budget breakdown)
- Asks the AI to process and analyze that data
- Requests specific calculations and insights
- Works with provided information rather than generating new content

**When to use this type:**
- Analyzing data or information
- Processing lists, tables, or structured input
- Transforming data from one format to another
- Working with provided information to generate insights

---

### Example 5: Combining Types

**Real-world scenario:** You want to create a study guide.

**Instructional approach:**
```
Create a study guide for Chapter 5 of a biology textbook. 
Include key terms, main concepts, and practice questions.
```

**Rule-based approach:**
```
Create a study guide following these rules:
- Must cover all 10 key terms from Chapter 5
- Each concept explanation must be under 50 words
- Include 5 multiple-choice questions
- Format with clear headings and bullet points
- Use simple language
```

**Data-based approach:**
```
Here are the key terms from Chapter 5:
- Photosynthesis
- Chlorophyll
- Stomata
- Glucose
- ATP

Create a study guide that defines each term, explains how they relate, 
and includes 3 practice questions. Format as a structured document.
```

**Conversational approach:**
```
I'm studying Chapter 5 of my biology textbook and I'm having trouble 
understanding some concepts. Can you help me create a study guide? 
What do you think are the most important things to focus on?
```

**Key insight:** Often, the best prompts combine elements from multiple types. For example, you might use an instructional prompt with rule-based constraints, or a data-based prompt with conversational follow-up.

## 4. Summary / Key Takeaways

- **Instructional prompts** give direct commands—use them when you need a specific output or action
- **Conversational prompts** invite dialogue—use them for brainstorming, exploration, or collaborative problem-solving
- **Rule-based prompts** establish guidelines—use them when you need consistent formatting, constraints, or structured processes
- **Data-based prompts** work with structured input—use them when you have data to analyze, process, or transform
- **Each type has strengths:** Choose the type that best matches your goal and situation
- **You can combine types:** Many effective prompts blend elements from multiple types
- **Context matters:** The same goal can be achieved with different prompt types depending on what you need
- **Practice helps:** The more you experiment with different types, the better you'll become at choosing the right one

