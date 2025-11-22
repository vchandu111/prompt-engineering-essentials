# Zero-Shot vs Few-Shot Prompting

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand zero-shot prompting | Learn what it means and when it works |
| 2 | Understand few-shot prompting | Learn what it means and when it helps |
| 3 | Know when to use each approach | Recognize which situations call for which technique |
| 4 | Apply the right technique | Choose zero-shot or few-shot based on your needs |

## 1. Introduction

Imagine you're teaching a friend how to do something. You have two approaches:

**Approach 1:** You just tell them what to do. "Make a sandwich." They figure it out based on general knowledge.

**Approach 2:** You show them examples first. "Here's how I made a sandwich yesterday: I put bread, then turkey, then cheese, then bread. Now you make one the same way." They follow your example.

**Zero-shot prompting** is like Approach 1—you ask the AI to do something without giving examples. **Few-shot prompting** is like Approach 2—you provide examples to guide the AI.

Both approaches work, but in different situations. Understanding when to use each one helps you get better results from AI.

In this lesson, we'll explore:
- What zero-shot and few-shot prompting mean
- When each approach works best
- How to decide which one to use
- Simple analogies to understand the concepts

## 2. Deep-Dive Explanation

### Zero-Shot Prompting

**What it means:** "Zero-shot" means zero examples. You ask the AI to do something without showing it any examples of what you want.

**Simple definition:** Asking the AI to perform a task based on its general training, without providing specific examples.

**Analogy:** Like asking someone to "write a poem" without showing them any poem examples. They use their general knowledge of what poems are.

**When it works:**
- The task is straightforward and well-understood
- The AI has strong general knowledge about the task
- You want a quick answer without setup
- The task doesn't require a specific format or style

**Example:**
```
Write a haiku about spring.
```
(No examples provided—the AI uses its general knowledge of haikus)

---

### Few-Shot Prompting

**What it means:** "Few-shot" means you provide a few examples (usually 2-5) to show the AI what you want.

**Simple definition:** Asking the AI to perform a task by first showing it examples of similar tasks, then asking it to do the same thing.

**Analogy:** Like showing someone 3 examples of haikus, then asking them to write one in the same style. They learn from the examples.

**When it works:**
- You need a specific format or style
- The task is nuanced or has particular requirements
- The AI might not get it right on the first try without examples
- You want consistency with a particular approach

**Example:**
```
Here are some examples of haikus:

Example 1:
Cherry blossoms bloom
Soft petals dance in the breeze
Spring has arrived now

Example 2:
Morning dew on grass
Birds sing their cheerful songs
Nature wakes again

Now write a haiku about spring in the same style.
```
(Examples provided to guide the AI)

---

### When Zero-Shot is Enough

Zero-shot works well when:

1. **The task is simple and common:**
   - "Summarize this article"
   - "Translate this to Spanish"
   - "Explain what photosynthesis is"

2. **The AI has strong general knowledge:**
   - Well-known facts
   - Common formats (emails, lists, etc.)
   - Standard explanations

3. **You want flexibility:**
   - You're okay with the AI's natural approach
   - You don't need a specific style
   - You want variety

4. **Speed matters:**
   - You want a quick answer
   - You don't want to write examples
   - The task is straightforward

**Example where zero-shot works:**
```
Explain how a bicycle works.
```
(The AI has enough general knowledge to explain this without examples)

---

### When Few-Shot Improves Quality

Few-shot helps when:

1. **You need a specific format:**
   - Custom report formats
   - Particular writing styles
   - Structured outputs

2. **The task is nuanced:**
   - Subtle distinctions matter
   - Specific tone or approach needed
   - Complex requirements

3. **Consistency is important:**
   - Multiple similar outputs needed
   - Following a particular pattern
   - Matching a specific style

4. **Zero-shot might miss the mark:**
   - The AI might interpret it differently than you want
   - The format isn't standard
   - The style is particular

**Example where few-shot helps:**
```
Here are examples of product descriptions I like:

Example 1:
"FitTrack Pro - Your personal fitness companion. Track steps, monitor heart rate, 
and achieve your goals with our sleek, water-resistant design. Perfect for active 
lifestyles. $99."

Example 2:
"EcoBottle - Sustainable hydration for the conscious consumer. Made from recycled 
materials, keeps drinks cold for 24 hours. Join thousands making a difference. $29."

Now write a product description for a wireless headphone in this same style.
```
(Examples show the specific style you want)

---

### The Teaching Analogy

Think of it like teaching:

**Zero-Shot (No Examples):**
- Teacher: "Write an essay about climate change."
- Student: Uses general knowledge to write an essay
- Works if the student knows what essays are

**Few-Shot (With Examples):**
- Teacher: "Here are 3 example essays. Notice they have an introduction, 3 body paragraphs, and a conclusion. Now write your own essay about climate change in the same format."
- Student: Follows the examples to match the format
- Works better when you need a specific format or style

---

### Key Differences

| Aspect | Zero-Shot | Few-Shot |
|--------|-----------|----------|
| Examples provided | None | 2-5 examples |
| Setup time | Fast (just ask) | Slower (need to write examples) |
| Flexibility | High (AI chooses approach) | Lower (follows examples) |
| Consistency | Variable | More consistent |
| Best for | Simple, common tasks | Specific formats, nuanced tasks |
| When to use | Quick answers, general tasks | Custom formats, specific styles |

---

## 3. Examples

### Example 1: Simple Task (Zero-Shot Works)

**Zero-Shot Prompt:**
```
Summarize this article in 3 sentences.
```
(No examples needed—summarization is straightforward)

**Why zero-shot works:** Summarization is a common, well-understood task. The AI knows what summaries are and can do it without examples.

---

### Example 2: Specific Format Needed (Few-Shot Helps)

**Zero-Shot Prompt:**
```
Write a product review.
```
(Might work, but could be inconsistent or miss your preferred style)

**Few-Shot Prompt:**
```
Here are examples of product reviews I like:

Example 1:
"⭐⭐⭐⭐⭐ Excellent value!
I've been using this for 3 months and it's exceeded expectations. The build quality 
is solid, and it does exactly what it promises. Only minor issue: the battery 
could last longer. Overall, highly recommend for the price point."

Example 2:
"⭐⭐⭐⭐ Good, with room for improvement
Solid product that does the job well. The design is sleek and it's easy to use. 
However, I wish it had more features. For the price, it's decent but not exceptional. 
Would buy again if on sale."

Now write a product review for a wireless mouse in this same style and format.
```

**Why few-shot helps:** The examples show the specific format (star rating, structure, tone) you want. Zero-shot might produce a different style.

---

### Example 3: Classification Task

**Zero-Shot Prompt:**
```
Classify this email as urgent, important, or low priority.
```
(Might work, but criteria might be unclear)

**Few-Shot Prompt:**
```
Here's how to classify emails:

Example 1:
Email: "Meeting moved to 3 PM today"
Classification: Urgent (time-sensitive, requires immediate action)

Example 2:
Email: "Quarterly report due next Friday"
Classification: Important (has a deadline but not immediate)

Example 3:
Email: "Company newsletter - March edition"
Classification: Low priority (informational, no action needed)

Now classify this email: "Your package will arrive tomorrow between 2-4 PM"
```

**Why few-shot helps:** The examples show your specific classification criteria. Zero-shot might use different standards.

---

### Example 4: Creative Writing Style

**Zero-Shot Prompt:**
```
Write a short story about a robot learning to paint.
```
(Will work, but style will be the AI's default)

**Few-Shot Prompt:**
```
Here are examples of the writing style I want:

Example 1:
"The robot's mechanical hand hovered over the canvas. Beep. Whir. Click. Each 
movement calculated, precise. But something was missing. The colors were perfect, 
the lines exact. Yet it felt... empty. The robot paused, its sensors detecting 
something it couldn't name. Emotion? Perhaps."

Example 2:
"Day 47. The robot had painted 1,203 canvases. All perfect. All identical. 
Then it saw a human child's drawing—messy, imperfect, alive. Something shifted 
in its circuits. For the first time, it wanted to create, not just replicate."

Now write a short story about a robot learning to paint in this same style.
```

**Why few-shot helps:** The examples show the specific tone, style, and approach you want. Zero-shot would produce a different style.

---

### Example 5: Data Extraction

**Zero-Shot Prompt:**
```
Extract the key information from this text.
```
(Might work, but format might be inconsistent)

**Few-Shot Prompt:**
```
Extract key information in this format:

Text: "John Smith, age 35, works as a software engineer at TechCorp. He lives 
in San Francisco and has 5 years of experience."
Extracted: Name: John Smith | Age: 35 | Job: Software Engineer | Company: 
TechCorp | Location: San Francisco | Experience: 5 years

Text: "Sarah Johnson is 28 years old. She's a marketing manager at DesignStudio 
in New York. She has been working there for 3 years."
Extracted: Name: Sarah Johnson | Age: 28 | Job: Marketing Manager | Company: 
DesignStudio | Location: New York | Experience: 3 years

Now extract key information from this text: "Mike Chen, 42, is a data scientist 
at DataFlow Inc. He's based in Seattle and has 8 years in the field."
```

**Why few-shot helps:** The examples show the exact format you want. Zero-shot might extract the info but in a different format.

---

## 4. Summary / Key Takeaways

- **Zero-shot means no examples:** You ask the AI to do something based on its general knowledge
- **Few-shot means with examples:** You provide 2-5 examples to guide the AI's approach
- **Zero-shot works for:** Simple, common tasks where the AI has strong general knowledge
- **Few-shot helps when:** You need specific formats, styles, or consistency
- **Zero-shot is faster:** No need to write examples, just ask
- **Few-shot is more precise:** Examples guide the AI to match your exact needs
- **Choose based on your needs:** Simple task? Zero-shot. Specific format? Few-shot.
- **You can combine approaches:** Start with zero-shot, then use few-shot if you need refinement

