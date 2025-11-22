# Formatting Your Prompts

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand why formatting matters | Learn how structure improves prompt clarity |
| 2 | Learn markdown formatting basics | Master headers, lists, delimiters, and code blocks |
| 3 | Apply formatting to prompts | Structure prompts for better readability and clarity |
| 4 | See formatting in practice | Examples of well-formatted prompts |

## 1. Introduction

Have you ever read a wall of text and felt overwhelmed? Or tried to find specific information in a messy document? Formatting matters—it makes information easier to read, understand, and follow.

**Formatting your prompts** means using structure, spacing, and markdown elements to make your prompts clear and organized. Just like a well-formatted document is easier to read, a well-formatted prompt is easier for the AI to understand and follow.

Think of it like giving directions:
- **Unformatted:** "Turn left then go straight then turn right at the big tree then you'll see it"
- **Formatted:** 
  ```
  1. Turn left on Main Street
  2. Go straight for 2 miles
  3. Turn right at the big oak tree
  4. You'll see the building on your left
  ```

The formatted version is much clearer, right? The same is true for prompts.

In this lesson, we'll cover:
- Why formatting matters
- Basic markdown elements for prompts
- How to structure prompts effectively
- Practical examples of well-formatted prompts

## 2. Deep-Dive Explanation

### Why Formatting Matters

**Formatting helps the AI:**
- Understand structure and hierarchy
- Identify different sections clearly
- Follow instructions in order
- Distinguish between different types of content

**Formatting helps you:**
- Write clearer prompts
- Organize your thoughts
- Make prompts easier to edit and refine
- Create reusable prompt templates

**Analogy:** Like a recipe. A well-formatted recipe has:
- Clear headings (Ingredients, Instructions)
- Numbered steps
- Organized lists
- Clear sections

A messy recipe is hard to follow. The same is true for prompts.

---

### Markdown Formatting Basics

Markdown is a simple way to format text. Here are the key elements for prompts:

#### Headers

Use `#` for headers to create sections:

```
# Main Title
## Section Heading
### Subsection
```

**Example in prompt:**
```
# Task: Write a Blog Post

## Requirements
[requirements here]

## Format
[format here]
```

---

#### Lists

Use `-` for bullet points or numbers for ordered lists:

```
- Item 1
- Item 2
- Item 3

1. First step
2. Second step
3. Third step
```

**Example in prompt:**
```
Create a blog post that includes:
- Introduction (hook + overview)
- 3 main sections with sub-points
- Conclusion with call-to-action
```

---

#### Delimiters

Use `---` to separate sections:

```
Section 1 content
---
Section 2 content
```

**Example in prompt:**
```
# Context
[context information]
---
# Task
[task description]
---
# Requirements
[requirements]
```

---

#### Code Blocks

Use triple backticks for code or structured content:

```
```
code or structured content here
```
```

**Example in prompt:**
```
Format the output as JSON:
```
{
  "key": "value"
}
```
```

---

#### Quotation Marks

Use quotes for specific phrases or terms:

```
Explain the concept of "machine learning"
```

**Example in prompt:**
```
Focus on the term "sustainable development" and explain what it means.
```

---

#### Bold and Italics

Use `**bold**` for emphasis and `*italic*` for subtle emphasis:

```
**Important:** This must be included.
*Note:* This is optional.
```

---

### Structuring Prompts Effectively

A well-structured prompt typically has:

1. **Clear sections** with headers
2. **Organized lists** for requirements
3. **Visual separation** between different parts
4. **Consistent formatting** throughout

**Basic structure:**
```
# Task Title

## Context
[Background information]

## Requirements
- Requirement 1
- Requirement 2
- Requirement 3

## Format
[Format specifications]

## Output
[What you want]
```

---

## 3. Examples

### Example 1: Unformatted vs Formatted

**Unformatted Prompt:**
```
Write a blog post about remote work productivity for people who work from 
home. It should be 800 words, include 5 tips, use a friendly tone, have 
an introduction and conclusion, and be formatted with headings. Make sure 
it's practical and actionable.
```
(Hard to read, easy to miss requirements)

**Formatted Prompt:**
```
# Task: Blog Post About Remote Work Productivity

## Context
- Target audience: People who work from home
- Purpose: Help improve productivity
- Tone: Friendly and encouraging

## Requirements
- Length: 800 words
- Structure:
  - Introduction (hook + overview)
  - 5 practical tips (each with brief explanation)
  - Conclusion (summary + encouragement)
- Formatting: Use clear headings and subheadings

## Content Guidelines
- Focus on practical, actionable advice
- Use examples where helpful
- Keep it engaging and readable
- Avoid generic tips—be specific

## Tone
Friendly, encouraging, practical (like a helpful colleague)
```
(Much clearer, easier to follow, hard to miss requirements)

**Why formatting helps:**
- Clear sections make it easy to see all requirements
- Organized structure helps the AI follow instructions
- Easier for you to edit and refine
- Less likely to miss important details

---

### Example 2: Complex Task with Formatting

**Unformatted:**
```
Create a business plan for a coffee shop. Include market analysis with 
target market and competitors, financial projections with startup costs 
and first year expenses and revenue, marketing strategy with 3 channels, 
operations plan with daily procedures, and executive summary. Make it 
professional and comprehensive.
```
(Overwhelming, hard to parse)

**Formatted:**
```
# Task: Business Plan for Coffee Shop

## Role
Act as a business consultant specializing in food service businesses.

## Structure
Create a comprehensive business plan with the following sections:

### 1. Executive Summary
- Business concept overview
- Key highlights from each section
- 1-2 pages

### 2. Market Analysis
- Target market description
- Competitor analysis (3-5 competitors)
- Market size and opportunity
- Customer demographics

### 3. Financial Projections
- Startup costs breakdown
- Monthly operating expenses (first year)
- Revenue projections (3 scenarios: conservative, realistic, optimistic)
- Break-even analysis

### 4. Marketing Strategy
- 3 main marketing channels
- Strategies for each channel
- Budget allocation
- Timeline for implementation

### 5. Operations Plan
- Daily operating procedures
- Staffing requirements
- Supply chain management
- Quality control measures

## Format Requirements
- Professional business plan format
- Use clear headings and subheadings
- Include tables for financial data
- Use bullet points for lists
- Total length: 8-10 pages

## Tone
Professional, comprehensive, data-driven
```
(Much more organized, clear sections, easier to follow)

**Why formatting helps:**
- Breaks complex task into clear sections
- Makes it easy to see all components
- Helps AI organize the response
- Easier to refine individual sections

---

### Example 3: Using Delimiters

**Without Delimiters:**
```
I need help writing an email. The context is I'm a project manager and 
a client is upset about a delayed delivery. The delay was due to supply 
chain issues. I need to apologize, explain what happened, and offer a 
solution. The tone should be professional but empathetic. Keep it under 
200 words.
```
(All mixed together)

**With Delimiters:**
```
# Task: Professional Apology Email

## Context
- Role: Project manager
- Situation: Client upset about delayed delivery
- Cause: Supply chain issues beyond our control
- Client relationship: Important, long-term client

---
## Requirements
- Acknowledge the issue and apologize
- Explain what happened (briefly, without excuses)
- Offer a specific solution
- Tone: Professional but empathetic
- Length: Under 200 words

---
## Format
- Professional business email
- Clear paragraphs
- Warm but professional closing
```
(Clear separation between context, requirements, and format)

**Why delimiters help:**
- Visually separates different types of information
- Makes it easy to see what's context vs. requirements
- Helps AI understand the structure
- Easier to read and edit

---

### Example 4: Using Lists Effectively

**Without Lists:**
```
Create a learning plan for Python. It should cover variables, data types, 
control flow, functions, object-oriented programming, file handling, and 
error handling. Include resources for each topic, practice exercises, and 
a timeline. Make it suitable for beginners.
```
(Hard to see all the topics)

**With Lists:**
```
# Task: Python Learning Plan for Beginners

## Topics to Cover
1. Variables and Data Types
2. Control Flow (if/else, loops)
3. Functions
4. Object-Oriented Programming
5. File Handling
6. Error Handling

## For Each Topic, Include:
- Brief explanation (2-3 sentences)
- Learning resources (courses, books, websites)
- Practice exercises (2-3 per topic)
- Estimated time to complete

## Timeline
- Total duration: 3 months
- Weekly breakdown with milestones
- Progress checkpoints

## Format
- Structured learning plan
- Clear sections for each topic
- Organized timeline
- Resource links where applicable
```
(Much easier to see all requirements)

**Why lists help:**
- Makes requirements easy to scan
- Clear structure
- Hard to miss items
- Easy to add or remove items

---

### Example 5: Combining Formatting Elements

**Comprehensive Formatted Prompt:**
```
# Task: Create a Marketing Campaign Plan

## Role
Act as a senior marketing strategist with 10 years of experience in 
digital marketing.

---
## Context
- Product: New fitness app for busy professionals
- Target audience: 25-40 year olds, office workers, want to get fit
- Budget: $10,000 for first 3 months
- Goal: 1,000 app downloads in first month

---
## Campaign Components

### 1. Strategy Overview
- Campaign objectives
- Target audience personas (2-3)
- Key messaging
- Unique selling propositions

### 2. Channel Strategy
For each channel, provide:
- **Social Media (Instagram, LinkedIn)**
  - Content strategy
  - Posting schedule
  - Budget allocation
  
- **Content Marketing**
  - Blog topics (5-7 ideas)
  - Content calendar
  - Distribution plan
  
- **Paid Advertising**
  - Platform recommendations
  - Ad creative concepts
  - Budget breakdown

### 3. Timeline
- Month 1: [activities]
- Month 2: [activities]
- Month 3: [activities]

### 4. Metrics & KPIs
- Key metrics to track
- Success criteria
- Reporting structure

---
## Format Requirements
- Professional marketing plan document
- Use clear headings and subheadings
- Include tables for budgets and timelines
- Use bullet points for lists
- Total length: 5-7 pages

---
## Tone
Strategic, data-driven, actionable, professional
```
(Well-organized, clear structure, easy to follow)

**Why comprehensive formatting helps:**
- Clear hierarchy with headers
- Organized sections with delimiters
- Easy-to-scan lists
- Clear format requirements
- Professional structure

---

## 4. Summary / Key Takeaways

- **Formatting improves clarity:** Well-structured prompts are easier for the AI to understand and follow
- **Use headers for sections:** `#`, `##`, `###` create clear hierarchy
- **Use lists for requirements:** Bullet points and numbered lists make requirements easy to scan
- **Use delimiters for separation:** `---` visually separates different types of information
- **Use code blocks for structured content:** Triple backticks for code, JSON, or formatted examples
- **Be consistent:** Use the same formatting patterns throughout your prompt
- **Structure helps organization:** Clear sections make prompts easier to write, read, and refine
- **Practice makes perfect:** The more you format prompts, the more natural it becomes

