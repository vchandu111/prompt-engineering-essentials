# Principles: Direction, Format, Role & Examples

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Apply the four key principles | Learn how to give direction, specify format, set roles, and provide examples |
| 2 | Understand each principle | Know what each principle means and why it matters |
| 3 | Combine principles effectively | Use multiple principles together for better results |
| 4 | See practical applications | Understand how to apply these principles in real prompts |

## 1. Introduction

Think of writing a good prompt like giving someone clear instructions to complete a task. You need to tell them:
- **What to do** (direction)
- **How to present it** (format)
- **Who they are** (role)
- **Show them examples** (examples)

These are the four key principles of effective prompting. When you combine them, you get prompts that produce exactly what you need.

In this lesson, we'll explore each principle:
1. **Giving Direction**—telling the AI *how* to reply
2. **Specify Format**—defining the output structure (lists, tables, JSON, etc.)
3. **Role / Persona**—setting who the AI should act as
4. **Provide Examples**—showing the AI what you want

By the end, you'll understand how to use these principles individually and together to create powerful prompts.

## 2. Deep-Dive Explanation

### Principle 1: Giving Direction

**What it means:** Telling the AI *how* to approach the task, not just *what* to do.

**Why it matters:** The same task can be approached in many ways. Direction guides the AI to use the approach you want.

**How to apply it:**
- Specify the approach: "Compare these options by listing pros and cons"
- Set the method: "Explain this step by step"
- Define the perspective: "Analyze this from a business perspective"
- Guide the process: "Start with the most important point, then provide details"

**Examples:**
- "Explain photosynthesis" → "Explain photosynthesis by breaking it down into three stages: light capture, energy conversion, and sugar production"
- "Write a summary" → "Write a summary by first identifying the main points, then condensing each into one sentence"
- "Analyze this data" → "Analyze this data by calculating averages first, then identifying trends, then making recommendations"

---

### Principle 2: Specify Format

**What it means:** Telling the AI exactly how to structure the output (lists, tables, JSON, paragraphs, etc.).

**Why it matters:** The same information can be presented in many formats. Specifying format ensures you get output you can actually use.

**How to apply it:**
- Name the format: "Format as a bulleted list"
- Describe structure: "Create a table with three columns"
- Specify organization: "Use headings and subheadings"
- Define layout: "Format as JSON with these keys"

**Common formats:**
- **Lists:** Bulleted, numbered, nested
- **Tables:** With specific columns and rows
- **JSON/Structured data:** For programmatic use
- **Paragraphs:** For narrative content
- **Sections:** With clear headings
- **Code blocks:** For technical content

**Examples:**
- "List productivity tips" → "List 5 productivity tips as a numbered list, with each tip as a heading followed by a 2-sentence explanation"
- "Compare products" → "Compare these products in a table with columns: Product Name, Price, Key Features, Best For"
- "Extract data" → "Extract the information as JSON with keys: name, age, location, occupation"

---

### Principle 3: Role / Persona

**What it means:** Telling the AI to act as a specific person or expert with particular knowledge, perspective, or style.

**Why it matters:** Different roles bring different expertise, perspectives, and communication styles. Setting a role helps the AI match your needs.

**How to apply it:**
- Define the role: "Act as a nutritionist"
- Specify expertise: "You are a software engineer with 10 years of experience"
- Set the audience: "Act as a teacher explaining to 10-year-olds"
- Combine role and context: "You are a business consultant advising a startup"

**Common roles:**
- **Experts:** Doctor, lawyer, engineer, teacher, etc.
- **Personas:** Friendly colleague, strict professor, creative writer, etc.
- **Audience-specific:** Teacher for kids, advisor for beginners, etc.
- **Context-specific:** Customer service rep, technical writer, etc.

**Examples:**
- "Explain nutrition" → "Act as a nutritionist and explain basic nutrition principles to someone starting a healthy eating plan"
- "Write marketing copy" → "Act as a senior marketing copywriter and write product descriptions for an e-commerce site"
- "Debug code" → "Act as an experienced software engineer and explain how to debug this code, showing your thought process"

---

### Principle 4: Provide Examples

**What it means:** Showing the AI examples of what you want, so it can match the style, format, or approach.

**Why it matters:** Examples are the clearest way to show the AI exactly what you're looking for. They eliminate guesswork.

**How to apply it:**
- Show 2-5 examples of the desired output
- Make examples representative of what you want
- Include variety if helpful, or consistency if you want uniformity
- Use examples to establish patterns

**When to use examples:**
- When format matters (specific structure needed)
- When style matters (particular tone or approach)
- When consistency matters (multiple similar outputs)
- When nuance matters (subtle distinctions)

**Examples:**
- "Write product descriptions" → Provide 3 examples of product descriptions you like, then ask for more in the same style
- "Classify emails" → Show 3 examples of email classifications with explanations, then ask for classifications following the same pattern
- "Format data" → Show 2 examples of the desired data format, then ask for new data in that format

---

### Combining Principles

The most effective prompts often combine multiple principles:

**Example combining all four:**
```
Act as a business consultant (ROLE) and analyze this company's financial data. 
Start by calculating key metrics, then identify trends, then provide 
recommendations (DIRECTION). Format your analysis as a structured report with 
three sections: Key Metrics (as a table), Trends (as bullet points), and 
Recommendations (as numbered list) (FORMAT). 

Here's an example of the style I want:
[Example analysis showing the format and depth]

Now analyze this data: [data]
```

This prompt uses:
- ✅ **Role:** Business consultant
- ✅ **Direction:** Calculate metrics → identify trends → provide recommendations
- ✅ **Format:** Structured report with specific sections and formats
- ✅ **Examples:** Shows the desired style

---

## 3. Examples

### Example 1: Giving Direction

**Without Direction:**
```
Explain how a car engine works.
```
(Generic explanation, unclear approach)

**With Direction:**
```
Explain how a car engine works by breaking it down into four main stages: 
intake, compression, combustion, and exhaust. For each stage, explain what 
happens and why it matters. Start with the simplest concept and build up to 
the more complex ones.
```
(Clear approach: four stages, progressive complexity)

**Why it's better:** The direction tells the AI *how* to explain (by stages, progressively), not just *what* to explain.

---

### Example 2: Specifying Format

**Without Format:**
```
Compare these three laptops.
```
(Unclear how to present the comparison)

**With Format:**
```
Compare these three laptops in a table with the following columns:
- Model Name
- Price
- Processor
- RAM
- Storage
- Battery Life
- Best For (one sentence)

Include a row for each laptop, then add a summary row with your recommendation.
```
(Clear table structure)

**Why it's better:** The format specification ensures you get a structured table you can easily read and compare, rather than paragraphs that are harder to scan.

---

### Example 3: Setting Role

**Without Role:**
```
Explain nutrition basics.
```
(Generic explanation, unclear perspective)

**With Role:**
```
Act as a registered dietitian and explain basic nutrition principles to someone 
who is just starting to learn about healthy eating. Use simple language, avoid 
jargon, and focus on practical, actionable advice they can implement today.
```
(Specific expertise and communication style)

**Why it's better:** The role (registered dietitian) brings expertise and a specific communication approach (simple, practical) that matches the audience (beginners).

---

### Example 4: Providing Examples

**Without Examples:**
```
Write product descriptions for these items.
```
(Might work, but style could be inconsistent)

**With Examples:**
```
Here are examples of product descriptions I like:

Example 1:
"EcoWater Bottle - Stay hydrated sustainably. Made from recycled materials, 
keeps drinks cold for 24 hours. Perfect for gym, office, or adventures. 
Join 50,000+ happy customers. $29.99"

Example 2:
"SmartFit Tracker - Your fitness companion. Tracks steps, heart rate, and 
sleep. Syncs with your phone. Waterproof design. Start your fitness journey 
today. $79.99"

Now write product descriptions for these items in the same style: [items]
```
(Establishes the exact style: benefit-focused, includes social proof, specific price format)

**Why it's better:** The examples show the exact style, tone, structure, and elements (benefits, social proof, price) you want, ensuring consistency.

---

### Example 5: Combining All Principles

**Weak Prompt (No Principles):**
```
Help me write a business email.
```
(Too vague, no guidance)

**Strong Prompt (All Principles):**
```
Act as a professional business communication expert (ROLE) and help me write an 
email to a client. 

Structure the email as follows: Start with a warm greeting and reference to 
our previous conversation, then clearly state the purpose, provide the necessary 
details in bullet points, and end with a friendly closing and call-to-action 
(DIRECTION).

Format: Professional business email with clear paragraphs, use bullet points 
for the details section, keep it under 200 words (FORMAT).

Here's an example of the tone and style I want:
[Example email showing professional but friendly tone]

Now write the email about: [topic]
```
(Uses all four principles)

**Why it's better:**
- ✅ **Role:** Business communication expert brings the right expertise
- ✅ **Direction:** Clear structure (greeting → purpose → details → closing)
- ✅ **Format:** Professional email, bullet points, word limit
- ✅ **Examples:** Shows the desired tone and style

This combination ensures you get exactly what you need.

---

### Example 6: Practical Application - Report Writing

**Without Principles:**
```
Write a report about the sales data.
```
(Unclear what kind of report or how to structure it)

**With Principles:**
```
Act as a business analyst (ROLE) and create a sales report. 

Analyze the data by: (1) calculating total sales and growth percentage, 
(2) identifying the top 3 products, (3) comparing this quarter to last 
quarter, (4) providing 3 recommendations for improvement (DIRECTION).

Format the report as: Executive Summary (one paragraph), Key Metrics (table), 
Top Products (numbered list with sales figures), Quarter Comparison (bullet 
points), Recommendations (numbered list) (FORMAT).

Example of the analysis depth I want:
[Example showing detailed analysis style]

Now analyze this sales data: [data]
```
(Combines role, direction, format, and examples)

**Result:** A structured, professional report that follows your exact specifications.

---

## 4. Summary / Key Takeaways

- **Give Direction:** Tell the AI *how* to approach the task, not just *what* to do
- **Specify Format:** Define exactly how the output should be structured (lists, tables, JSON, etc.)
- **Set Role/Persona:** Tell the AI to act as a specific expert or persona with particular knowledge and style
- **Provide Examples:** Show the AI examples of what you want to establish style, format, and approach
- **Combine principles:** The most effective prompts often use multiple principles together
- **Start simple, add complexity:** Begin with one principle, then add others as needed
- **Practice makes perfect:** The more you use these principles, the more natural they become
- **Match principles to needs:** Different tasks benefit from different combinations of principles

