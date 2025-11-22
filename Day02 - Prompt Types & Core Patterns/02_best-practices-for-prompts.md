# Best Practices for Prompts

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Apply specificity in prompts | Learn how to be specific and clear in your instructions |
| 2 | Provide effective context | Understand how to give the AI the background information it needs |
| 3 | Structure step-by-step instructions | Break down complex tasks into clear steps |
| 4 | Set appropriate tone and style | Guide the AI to match your desired communication style |
| 5 | Recognize and avoid bias | Understand how to write prompts that produce fair, balanced outputs |

## 1. Introduction

Writing good prompts is like giving good directions. If you tell someone "Go somewhere nice," they might end up anywhere. But if you say "Go to the coffee shop on Main Street, it's the one with the blue awning, and order a large latte," they know exactly what to do.

**Best practices for prompts** are the guidelines that help you write directions that AI can follow effectively. These practices aren't rigid rules—they're principles that, when applied, dramatically improve the quality of AI responses.

In this lesson, we'll cover five key best practices:
1. **Specificity**—being clear and detailed
2. **Providing context**—giving background information
3. **Step-by-step instructions**—breaking down complex tasks
4. **Tone & style**—matching your communication needs
5. **Avoiding bias**—ensuring fair and balanced outputs

Master these practices, and you'll see a significant improvement in how AI responds to your prompts.

## 2. Deep-Dive Explanation

### 1. Specificity

**What it means:** Being specific means providing clear, detailed information instead of vague or general instructions.

**Why it matters:** Vague prompts force the AI to guess what you want. Specific prompts give the AI a clear target to hit.

**How to be specific:**
- Use exact numbers and measurements when relevant
- Specify formats, lengths, and structures
- Name exact topics, concepts, or elements to include
- Define what "good" or "complete" means for your task

**Vague vs Specific:**

| Vague | Specific |
|-------|----------|
| "Write about dogs" | "Write a 300-word informative article about dog training for first-time dog owners" |
| "Make a schedule" | "Create a daily schedule for a college student with classes from 9 AM-12 PM, study time 2-5 PM, formatted as a time-blocked calendar" |
| "Explain this" | "Explain photosynthesis to a 10-year-old using a cooking analogy, keep it under 150 words" |

---

### 2. Providing Context

**What it means:** Context is the background information that helps the AI understand the situation, audience, purpose, and constraints of your request.

**Why it matters:** Without context, the AI doesn't know who the content is for, why it's needed, or what constraints exist. Context helps the AI make better decisions about tone, complexity, and content.

**What context to include:**
- **Audience:** Who is this for? (beginners, experts, children, professionals)
- **Purpose:** Why is this needed? (learning, marketing, documentation, etc.)
- **Situation:** What's the context? (work project, personal learning, client request)
- **Constraints:** What limitations exist? (time, resources, format requirements)

**Example:**

**Without context:**
```
Write an email.
```

**With context:**
```
Write a professional email to a client apologizing for a delayed project delivery. 
The client is a small business owner. The delay was due to unexpected technical issues. 
Tone should be apologetic but confident, showing we have a plan to fix it. 
Keep it concise (under 200 words) and include next steps.
```

---

### 3. Step-by-Step Instructions

**What it means:** Breaking complex tasks into clear, sequential steps that the AI can follow.

**Why it matters:** Complex tasks can overwhelm the AI or lead to incomplete outputs. Step-by-step instructions provide a clear roadmap.

**How to structure steps:**
- Number or bullet your steps clearly
- Make each step a single, clear action
- Order steps logically (what comes first, second, third)
- Specify what the output should look like at each step

**Example:**

**Without steps:**
```
Create a business plan.
```

**With steps:**
```
Create a business plan following these steps:
1. Write a one-paragraph executive summary
2. List 5 key business objectives
3. Describe the target market in 2-3 sentences
4. Outline 3 main products or services
5. Provide a basic financial projection (revenue and expenses for first year)
Format each section with clear headings.
```

---

### 4. Tone & Style

**What it means:** Tone is the attitude or feeling conveyed in writing (formal, friendly, professional, casual). Style refers to how something is written (concise, detailed, technical, simple).

**Why it matters:** The same information can be communicated very differently depending on tone and style. Matching the right tone and style to your audience and purpose is crucial.

**How to specify tone and style:**
- Name the tone explicitly: "friendly," "professional," "encouraging," "formal"
- Describe the style: "concise," "detailed," "simple language," "technical"
- Give examples: "Write like you're explaining to a friend"
- Reference the audience: "Use language appropriate for 10-year-olds"

**Examples:**

**Without tone/style:**
```
Write a product description.
```

**With tone/style:**
```
Write a product description for a fitness app. 
Tone: energetic and motivating. 
Style: concise and benefit-focused. 
Use action words and avoid technical jargon. 
Target audience: busy professionals who want to get fit.
```

---

### 5. Avoiding Bias

**What it means:** Writing prompts that don't reinforce stereotypes, unfair assumptions, or one-sided perspectives. Ensuring outputs are balanced and fair.

**Why it matters:** AI models learn from training data that may contain biases. Your prompts can either reinforce or counteract these biases. Being mindful helps produce fair, inclusive outputs.

**How to avoid bias:**
- Ask for diverse perspectives: "Include examples from different backgrounds"
- Avoid assumptions: Don't assume gender, age, or other characteristics
- Request balanced views: "Present multiple perspectives on this topic"
- Be explicit about inclusivity: "Use examples that represent diverse experiences"

**Examples:**

**Potentially biased:**
```
Write about great scientists.
```
(This might default to well-known male scientists)

**More inclusive:**
```
Write about great scientists, including both men and women from diverse 
backgrounds and time periods. Include at least 3 examples from different 
countries and eras.
```

**Potentially biased:**
```
Describe a typical office worker.
```
(This might reinforce stereotypes)

**More inclusive:**
```
Describe the daily routine of an office worker, considering that office 
workers can have various roles, backgrounds, and work styles.
```

---

### Quick Reference: Do's and Don'ts

**DO:**
- ✅ Be specific about what you want
- ✅ Provide context (audience, purpose, situation)
- ✅ Break complex tasks into steps
- ✅ Specify tone and style
- ✅ Ask for diverse, balanced perspectives
- ✅ Include format and length requirements
- ✅ Give examples when helpful

**DON'T:**
- ❌ Use vague language ("something good," "make it better")
- ❌ Assume the AI knows your context
- ❌ Give overly complex single instructions
- ❌ Leave tone and style to chance
- ❌ Reinforce stereotypes or biases
- ❌ Forget to specify format requirements
- ❌ Be too brief when the task is complex

## 3. Examples

### Example 1: Specificity in Action

**Vague Prompt:**
```
Help me with my presentation.
```

**Improved Prompt (Specific):**
```
Help me create a 10-slide presentation about renewable energy for a high school 
science class. Each slide should have:
- A clear title
- 2-3 bullet points
- One relevant image suggestion
Topics to cover: solar power, wind energy, and hydroelectric power. 
Use simple language appropriate for 15-16 year olds. 
Format as a slide-by-slide outline.
```

**Why it's better:**
- Specifies exact number of slides (10)
- Defines audience (high school science class, 15-16 year olds)
- Lists exact topics to cover
- Specifies structure (title, bullet points, image suggestions)
- Sets language level (simple)
- Defines format (slide-by-slide outline)

---

### Example 2: Providing Context

**Without Context:**
```
Write a summary.
```

**With Context:**
```
I'm a college student studying psychology. I need to summarize a research paper 
about memory formation for my study notes. The paper is 20 pages long and covers 
three main experiments. I need a summary that:
- Explains the main findings in simple terms
- Highlights the three key experiments
- Is about 500 words
- Uses bullet points for easy review
- Focuses on practical implications for learning
```

**Why context matters:**
- Audience: college student (affects complexity level)
- Purpose: study notes (affects format and focus)
- Background: psychology student (affects terminology)
- Specific requirements: 500 words, bullet points, practical focus

---

### Example 3: Step-by-Step Instructions

**Without Steps:**
```
Plan a marketing campaign.
```

**With Steps:**
```
Plan a marketing campaign for a new coffee shop opening in a suburban area. 
Follow these steps:
1. Identify the target audience (describe who they are)
2. List 3 main marketing channels to use (e.g., social media, local events, etc.)
3. Create 5 key messages to communicate
4. Suggest a timeline for the first 3 months (month-by-month activities)
5. Provide 3 metrics to measure success
Format as a structured plan with clear sections for each step.
```

**Why steps help:**
- Breaks a complex task into manageable pieces
- Provides clear structure for the AI to follow
- Ensures all important aspects are covered
- Makes it easier to evaluate the output

---

### Example 4: Tone & Style

**Without Tone/Style:**
```
Write an email to my team.
```

**With Tone/Style:**
```
Write an email to my team announcing that we've successfully completed a major 
project ahead of schedule. 
Tone: celebratory and appreciative. 
Style: warm and professional. 
Acknowledge everyone's hard work, mention specific achievements, and express 
gratitude. Keep it concise (under 250 words) and end on a positive note 
about what's next.
```

**Why tone/style matters:**
- Tone (celebratory, appreciative) sets the emotional tone
- Style (warm, professional) balances friendliness with professionalism
- Specific requirements (acknowledge work, mention achievements) guide content
- Length constraint (under 250 words) ensures conciseness

---

### Example 5: Avoiding Bias

**Potentially Biased:**
```
Write about successful entrepreneurs.
```

**More Inclusive:**
```
Write about successful entrepreneurs from diverse backgrounds. Include:
- At least 2 examples of women entrepreneurs
- At least 2 examples from different countries/regions
- Examples from different industries
- A mix of well-known and lesser-known entrepreneurs
Focus on their achievements and the diverse paths they took to success.
```

**Why it's better:**
- Explicitly requests diversity (gender, geography, industry)
- Avoids defaulting to the most famous (often male, Western) examples
- Ensures representation across different dimensions
- Focuses on achievements rather than assumptions

---

### Example 6: Combining Best Practices

**Weak Prompt:**
```
Write something about time management.
```

**Strong Prompt (Combining all practices):**
```
Write a 400-word article about time management for remote workers who are 
struggling with work-life balance.

Context:
- Target audience: People new to remote work (last 1-2 years)
- Purpose: Help them establish better boundaries and productivity
- Situation: Many are working longer hours and feeling overwhelmed

Requirements:
1. Start with a brief introduction explaining why time management is especially 
   challenging for remote workers
2. Provide 5 practical tips with brief explanations
3. Include one real-world scenario example
4. End with an encouraging conclusion

Tone: Friendly and supportive (like a helpful colleague)
Style: Practical and actionable (avoid theory, focus on what to do)
Format: Standard article with clear headings and bullet points

Avoid: Generic advice that could apply to anyone. Focus specifically on 
remote work challenges.
```

**Why it's effective:**
- ✅ Specific (400 words, 5 tips, clear structure)
- ✅ Provides context (audience, purpose, situation)
- ✅ Step-by-step structure (numbered requirements)
- ✅ Tone and style specified (friendly, practical)
- ✅ Avoids generic content (focuses on remote work specifically)

## 4. Summary / Key Takeaways

- **Be specific:** Use exact numbers, formats, and requirements instead of vague language
- **Provide context:** Tell the AI who the audience is, what the purpose is, and what constraints exist
- **Use step-by-step instructions:** Break complex tasks into clear, sequential steps
- **Specify tone and style:** Guide the AI to match your desired communication approach
- **Avoid bias:** Write prompts that request diverse, balanced, and inclusive outputs
- **Combine practices:** The best prompts often use multiple best practices together
- **Practice makes perfect:** The more you apply these practices, the more natural they become
- **Small improvements matter:** Even adding a little specificity or context can dramatically improve outputs

