# Common Mistakes in Prompts

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Identify common prompt mistakes | Recognize the most frequent errors people make when writing prompts |
| 2 | Understand why these mistakes happen | Learn what causes each type of mistake |
| 3 | Fix problematic prompts | Transform bad prompts into effective ones |
| 4 | Avoid mistakes in your own prompts | Apply this knowledge to write better prompts from the start |

## 1. Introduction

We all make mistakes when learning something new. When it comes to prompt engineering, certain mistakes are so common that they're almost universal. The good news? Once you know what to look for, these mistakes are easy to spot and fix.

Think of it like learning to drive. At first, you might forget to check your mirrors or signal before turning. But once you know these are common mistakes, you can watch for them and avoid them. The same is true for prompts.

In this lesson, we'll cover five of the most common prompt mistakes:
1. **Vague prompts**—too unclear to be useful
2. **Missing context**—the AI doesn't know the situation
3. **Too open-ended or overloaded**—either too broad or trying to do too much
4. **No format or length constraints**—unclear expectations
5. **No role or audience**—the AI doesn't know who it's writing for

For each mistake, we'll see what it looks like, why it's a problem, and how to fix it. By the end, you'll be able to spot these mistakes in your own prompts and correct them.

## 2. Deep-Dive Explanation

### Mistake 1: Vague Prompts

**What it looks like:**
- Prompts that are too general or unclear
- Missing specific details about what you want
- Using words like "something," "better," "good" without defining them

**Why it's a problem:**
- The AI has to guess what you want
- You'll get generic, unhelpful responses
- You'll waste time refining and regenerating

**How to fix it:**
- Replace vague words with specific details
- Add concrete requirements
- Define what "good" means for your task

**Example:**

**Vague:**
```
Write something about dogs.
```

**Better:**
```
Write a 300-word informative article about dog training for first-time dog owners. 
Include 5 practical tips for basic obedience training. Use a friendly, encouraging tone.
```

---

### Mistake 2: Missing Context

**What it looks like:**
- Prompts that don't explain the situation
- No information about audience, purpose, or background
- Assuming the AI knows what you're working on

**Why it's a problem:**
- The AI doesn't know who the content is for
- It can't tailor the response appropriately
- You'll get generic answers that don't fit your needs

**How to fix it:**
- Add who the audience is
- Explain the purpose or situation
- Provide relevant background information

**Example:**

**Missing context:**
```
Write an email.
```

**Better:**
```
Write a professional email to a client apologizing for a delayed project delivery. 
The client is a small business owner. The delay was due to unexpected technical issues. 
Tone should be apologetic but confident, showing we have a plan. Keep it under 200 words.
```

---

### Mistake 3: Too Open-Ended or Overloaded

**What it looks like:**
- **Too open-ended:** Prompts that are so broad they could go anywhere
- **Overloaded:** Prompts that try to do too many things at once

**Why it's a problem:**
- Open-ended prompts lead to unfocused, rambling responses
- Overloaded prompts confuse the AI or result in incomplete outputs
- You won't get what you actually need

**How to fix it:**
- **For open-ended:** Add focus, constraints, or specific goals
- **For overloaded:** Break into multiple prompts or prioritize what's most important

**Examples:**

**Too open-ended:**
```
Tell me about technology.
```

**Better (focused):**
```
Explain how artificial intelligence is being used in healthcare. Focus on three 
specific applications: medical imaging, drug discovery, and patient care. 
Keep it under 400 words and use simple language.
```

**Overloaded:**
```
Write a business plan that includes market analysis, financial projections, 
marketing strategy, operations plan, team structure, risk analysis, competitive 
analysis, and a 5-year growth plan, all formatted perfectly with charts and graphs.
```

**Better (focused):**
```
Create a business plan outline with the following sections:
1. Executive summary (one paragraph)
2. Market analysis (3 key points)
3. Basic financial projections (first year revenue and expenses)
4. Marketing strategy (3 main channels)
Format with clear headings. We'll expand each section in follow-up prompts.
```

---

### Mistake 4: No Format or Length Constraints

**What it looks like:**
- Prompts that don't specify desired format (essay, list, table, etc.)
- No length requirements (word count, number of items, etc.)
- Unclear about structure or organization

**Why it's a problem:**
- You might get a 50-word response when you needed 500 words
- You might get a paragraph when you needed a bulleted list
- You'll have to ask for revisions or reformat the output yourself

**How to fix it:**
- Specify format explicitly (list, table, essay, etc.)
- Set length requirements (word count, number of items, etc.)
- Describe the desired structure

**Example:**

**No constraints:**
```
Explain time management.
```

**Better:**
```
Explain time management in a 300-word article. Use a clear structure:
- Introduction (what time management is)
- 5 key principles (each with a brief explanation)
- Conclusion (one actionable takeaway)
Format with headings and bullet points.
```

---

### Mistake 5: No Role or Audience

**What it looks like:**
- Prompts that don't specify who the content is for
- No role definition for the AI (is it a teacher? advisor? writer?)
- Missing audience information (beginners? experts? children?)

**Why it's a problem:**
- The AI doesn't know how to adjust complexity or tone
- Content might be too simple or too complex for your needs
- Missing the perspective or expertise level you need

**How to fix it:**
- Specify the audience explicitly
- Define a role for the AI if helpful
- Describe the knowledge level or context

**Example:**

**No role/audience:**
```
Explain quantum physics.
```

**Better:**
```
Explain quantum physics to a high school student who has completed basic physics. 
Act as a patient teacher who uses analogies and simple examples. Avoid advanced 
mathematics. Focus on the core concepts: wave-particle duality, uncertainty principle, 
and quantum entanglement. Keep explanations under 200 words each.
```

---

## 3. Examples

### Example 1: Fixing a Vague Prompt

**Bad Prompt:**
```
Help me with my presentation.
```

**Problems:**
- ❌ Vague: "help" could mean anything
- ❌ No context: What's the presentation about? Who's it for?
- ❌ No format: What kind of help? Content? Design? Structure?
- ❌ No constraints: How long? What style?

**Good Prompt:**
```
Help me create a 10-slide presentation about renewable energy for a high school 
science class. Each slide should have a clear title and 2-3 bullet points. 
Topics to cover: solar power, wind energy, and hydroelectric power. 
Use simple language appropriate for 15-16 year olds. Format as a slide-by-slide outline.
```

**Why it's better:**
- ✅ Specific: 10 slides, clear topics
- ✅ Context: High school science class, specific age
- ✅ Format: Slide-by-slide outline with structure
- ✅ Constraints: Simple language, 2-3 bullets per slide

---

### Example 2: Adding Missing Context

**Bad Prompt:**
```
Write a summary.
```

**Problems:**
- ❌ No context: Summary of what? For whom? Why?
- ❌ No format: How long? What structure?
- ❌ No purpose: What should the summary focus on?

**Good Prompt:**
```
I'm a college student studying psychology. Summarize this 20-page research paper 
about memory formation for my study notes. Focus on:
- The three main experiments and their findings
- Practical implications for learning
- Key terms and definitions
Format as bullet points, about 500 words total. Use simple language I can review quickly.
```

**Why it's better:**
- ✅ Context: College student, study notes, psychology paper
- ✅ Specific focus: Three experiments, practical implications
- ✅ Format: Bullet points, 500 words
- ✅ Purpose: Quick review for studying

---

### Example 3: Fixing Open-Ended and Overloaded Prompts

**Bad Prompt (Too Open-Ended):**
```
Plan my business.
```

**Problems:**
- ❌ Way too broad: Could mean anything
- ❌ No focus: What aspect of business planning?
- ❌ No constraints: How detailed? What format?

**Good Prompt (Focused):**
```
Create a one-page business plan outline for a coffee shop. Include:
1. Business concept (one paragraph)
2. Target market (2-3 sentences)
3. Main products/services (bulleted list)
4. Basic financial needs (startup costs and first-year revenue estimate)
Format as a structured document with clear sections.
```

**Why it's better:**
- ✅ Focused: Coffee shop, one-page outline
- ✅ Specific sections: Clear what to include
- ✅ Format: Structured document
- ✅ Manageable scope: Not trying to do everything

**Bad Prompt (Overloaded):**
```
Write a complete marketing strategy that includes market research, competitor analysis, 
customer personas, pricing strategy, advertising campaigns for all channels, social media 
content calendar for 6 months, email marketing sequences, SEO strategy, influencer 
partnerships, PR plan, and budget breakdown with ROI projections.
```

**Problems:**
- ❌ Too many things: Trying to do everything at once
- ❌ Unrealistic: Can't do all this well in one prompt
- ❌ Will result in shallow, incomplete output

**Good Prompt (Focused):**
```
Create a marketing strategy outline for a new product launch. Focus on the first 3 months. 
Include:
1. Target audience description (one paragraph)
2. Three main marketing channels to prioritize
3. Key messages to communicate
4. Basic budget allocation (percentages, not dollar amounts)
Format as a structured plan. We'll develop detailed campaigns for each channel in 
follow-up prompts.
```

**Why it's better:**
- ✅ Focused scope: First 3 months, outline level
- ✅ Prioritized: Three main channels
- ✅ Realistic: Can be done well in one prompt
- ✅ Sets up follow-up: Acknowledges more detail will come later

---

### Example 4: Adding Format and Length Constraints

**Bad Prompt:**
```
Tell me about time management.
```

**Problems:**
- ❌ No format: Could be a paragraph, essay, list, etc.
- ❌ No length: Could be 50 words or 5000 words
- ❌ No structure: Unclear organization

**Good Prompt:**
```
Explain time management in a 400-word article. Structure it as:
- Introduction: What time management is and why it matters (50 words)
- 5 key principles with brief explanations (250 words)
- Conclusion: One actionable takeaway (100 words)
Format with clear headings and use bullet points for the principles section.
```

**Why it's better:**
- ✅ Specific format: Article with headings
- ✅ Length: 400 words with breakdown
- ✅ Structure: Clear sections with word allocations
- ✅ Formatting: Headings and bullet points specified

---

### Example 5: Adding Role and Audience

**Bad Prompt:**
```
Explain machine learning.
```

**Problems:**
- ❌ No audience: Too simple? Too complex? Unclear
- ❌ No role: What perspective should the AI take?
- ❌ No context: Why is this being explained?

**Good Prompt:**
```
Explain machine learning to a business professional who has no technical background 
but needs to understand it for work. Act as a business consultant who explains 
technical concepts in business terms. Focus on:
- What machine learning is (simple definition)
- How businesses use it (3 real-world examples)
- Why it matters for business (key benefits)
Keep it under 300 words and avoid technical jargon. Use business analogies where helpful.
```

**Why it's better:**
- ✅ Clear audience: Business professional, no technical background
- ✅ Defined role: Business consultant perspective
- ✅ Context: For work, needs practical understanding
- ✅ Constraints: 300 words, business language, examples
- ✅ Format guidance: Analogies, real-world examples

---

### Example 6: Combining Fixes

**Bad Prompt (Multiple Mistakes):**
```
Help me write something good about my product.
```

**Problems:**
- ❌ Vague: "something good" is unclear
- ❌ Missing context: What product? Who's it for?
- ❌ No format: What kind of content?
- ❌ No role/audience: Who's reading this?
- ❌ No constraints: Length? Tone? Style?

**Good Prompt (All Fixed):**
```
Write a product description for a fitness tracking app called FitLife. 

Context:
- Target audience: Busy professionals aged 25-40 who want to get healthier
- Purpose: Product page for an e-commerce website
- Key features: Step tracking, workout plans, nutrition logging, progress charts

Requirements:
- Length: 200-250 words
- Tone: Energetic and motivating (like a personal trainer)
- Style: Benefit-focused, avoid technical jargon
- Format: 3-4 short paragraphs with clear structure

Include:
- Opening hook that addresses their pain point (lack of time for fitness)
- 3 main benefits (convenience, motivation, results)
- Clear call-to-action at the end
```

**Why it's better:**
- ✅ Specific: Product name, exact features
- ✅ Context: Audience, purpose, situation
- ✅ Format: Paragraphs, 200-250 words
- ✅ Role/tone: Personal trainer energy
- ✅ Structure: Clear sections with requirements
- ✅ Constraints: Length, style, content requirements

## 4. Summary / Key Takeaways

- **Vague prompts are ineffective:** Replace unclear language with specific details and requirements
- **Context is crucial:** Always provide information about audience, purpose, and situation
- **Balance is key:** Avoid prompts that are too open-ended (unfocused) or overloaded (too much at once)
- **Specify format and length:** Always tell the AI what format you want and how long it should be
- **Define role and audience:** Help the AI understand who it's writing for and from what perspective
- **Most prompts have multiple issues:** Good prompts often fix several mistakes at once
- **Practice identifying mistakes:** The more you can spot these errors, the better you'll write prompts
- **Small fixes make big differences:** Even addressing one or two mistakes can dramatically improve outputs

