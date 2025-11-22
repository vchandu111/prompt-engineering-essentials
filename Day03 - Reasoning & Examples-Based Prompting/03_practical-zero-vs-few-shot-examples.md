# Practical Zero-Shot vs Few-Shot Examples

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | See zero-shot and few-shot in action | Compare real examples of both approaches |
| 2 | Understand when few-shot improves results | Recognize situations where examples make a difference |
| 3 | Apply these techniques practically | Use zero-shot and few-shot for real-world tasks |
| 4 | Learn from side-by-side comparisons | See the differences between approaches clearly |

## 1. Introduction

Theory is great, but seeing zero-shot and few-shot prompting in action is where you really understand the difference. In this lesson, we'll look at practical examples across different use cases, comparing zero-shot and few-shot approaches side by side.

You'll see:
- How the same task looks with and without examples
- When few-shot makes a significant difference
- When zero-shot is perfectly fine
- Real-world applications you can use immediately

By the end, you'll have a clear sense of when to use each approach and how to implement them effectively.

## 2. Deep-Dive Explanation

### Understanding the Examples

For each use case, we'll show:
1. **Zero-shot prompt:** The task without examples
2. **Zero-shot output:** What the AI produces
3. **Few-shot prompt:** The same task with examples
4. **Few-shot output:** What the AI produces with examples
5. **Why few-shot works better:** Explanation of the improvement

This side-by-side comparison helps you see the practical differences.

---

## 3. Examples

### Example 1: Text Classification

**Use Case:** Classifying customer feedback as positive, negative, or neutral

**Zero-Shot Prompt:**
```
Classify this customer feedback: "The product arrived quickly and works great, 
but the packaging was damaged."
```

**Zero-Shot Output:**
```
Positive
```
(Simple classification, but might miss nuance)

**Few-Shot Prompt:**
```
Classify customer feedback using these examples:

Example 1:
Feedback: "Love this product! Fast shipping and excellent quality."
Classification: Positive

Example 2:
Feedback: "Terrible experience. Product broke after one day. Very disappointed."
Classification: Negative

Example 3:
Feedback: "Product is okay. Does what it says, nothing special."
Classification: Neutral

Example 4:
Feedback: "Good product overall, but customer service was slow to respond."
Classification: Neutral (mixed feedback with both positive and negative aspects)

Now classify this feedback: "The product arrived quickly and works great, 
but the packaging was damaged."
```

**Few-Shot Output:**
```
Neutral (mixed feedback - positive aspects like fast shipping and good 
functionality, but negative aspect of damaged packaging)
```
(More nuanced, follows the classification pattern from examples)

**Why few-shot works better:** The examples show that mixed feedback should be classified as neutral, not just positive or negative. Zero-shot might default to "positive" and miss the negative aspect.

---

### Example 2: Creative Writing

**Use Case:** Writing social media captions in a specific brand voice

**Zero-Shot Prompt:**
```
Write a social media caption for a new coffee shop opening.
```

**Zero-Shot Output:**
```
☕ Exciting news! We're thrilled to announce the opening of our new coffee shop! 
Come visit us for the best coffee in town! #coffee #grandopening
```
(Generic, could be any coffee shop)

**Few-Shot Prompt:**
```
Write social media captions in this brand voice:

Example 1:
"Morning fuel, afternoon pick-me-up, evening comfort. We've got your coffee 
covered. ☕ Stop by and let's caffeinate together. #LocalCoffee #Community"

Example 2:
"Real talk: Life's too short for bad coffee. That's why we source only the 
finest beans and craft each cup with care. Your taste buds will thank you. 
#QualityCoffee #CraftBrew"

Example 3:
"New week, new coffee spot? We think yes. Come experience what happens when 
passion meets beans. See you soon, coffee lovers! ☕ #CoffeeLovers #NewSpot"

Now write a social media caption for a new coffee shop opening in this same voice.
```

**Few-Shot Output:**
```
"Grand opening vibes! We've been dreaming of this moment, and it's finally 
here. Come taste what happens when coffee meets community. Your new favorite 
spot awaits. ☕ #GrandOpening #CoffeeCommunity #LocalLove"
```
(Matches the brand voice: casual, community-focused, authentic)

**Why few-shot works better:** The examples establish a specific brand voice (casual, community-focused, authentic). Zero-shot produces generic marketing copy that doesn't match the brand personality.

---

### Example 3: Summarization

**Use Case:** Creating concise summaries in a specific format

**Zero-Shot Prompt:**
```
Summarize this article in 3 bullet points.
```

**Zero-Shot Output:**
```
• The article discusses renewable energy trends
• Solar and wind power are growing rapidly
• Government policies are supporting the transition
```
(Generic, might miss key details)

**Few-Shot Prompt:**
```
Summarize articles in this format:

Article: [Long article about climate change]
Summary:
• Main finding: Global temperatures rising 0.2°C per decade
• Key statistic: 40% reduction in emissions needed by 2030
• Action item: Governments must implement carbon pricing

Article: [Long article about AI development]
Summary:
• Main finding: AI capabilities doubling every 18 months
• Key statistic: 70% of companies adopting AI by 2025
• Action item: Businesses need to invest in AI training

Now summarize this article in the same format: [Article about remote work trends]
```

**Few-Shot Output:**
```
• Main finding: Remote work increasing 300% since 2020
• Key statistic: 60% of workers prefer hybrid models
• Action item: Companies must invest in remote infrastructure
```
(Follows the exact format: main finding, key statistic, action item)

**Why few-shot works better:** The examples show a specific summary structure (main finding, key statistic, action item). Zero-shot might summarize but in a different format, missing the structured approach you need.

---

### Example 5: Translation with Context

**Use Case:** Translating text while preserving tone and context

**Zero-Shot Prompt:**
```
Translate this to Spanish: "Hey, can you help me with this project? 
It's due tomorrow and I'm stuck."
```

**Zero-Shot Output:**
```
"Hola, ¿puedes ayudarme con este proyecto? Es mañana y estoy atascado."
```
(Literal translation, might lose casual tone)

**Few-Shot Prompt:**
```
Translate these casual, friendly English messages to Spanish, preserving 
the informal, friendly tone:

Example 1:
English: "Hey! Want to grab coffee later?"
Spanish: "¡Oye! ¿Quieres tomar un café más tarde?"

Example 2:
English: "Thanks so much for your help! You're the best."
Spanish: "¡Muchísimas gracias por tu ayuda! Eres el mejor."

Example 3:
English: "Sorry, I'm running a bit late. Be there in 10!"
Spanish: "Perdón, voy un poco tarde. ¡Llego en 10!"

Now translate this: "Hey, can you help me with this project? It's due 
tomorrow and I'm stuck."
```

**Few-Shot Output:**
```
"¡Oye! ¿Puedes ayudarme con este proyecto? Es mañana y estoy atascado."
```
(Preserves the casual, friendly tone better)

**Why few-shot works better:** The examples show how to preserve informal, friendly tone in translation. Zero-shot might produce a more formal translation that loses the original casual feel.

---

### Example 6: Data Extraction

**Use Case:** Extracting structured information from unstructured text

**Zero-Shot Prompt:**
```
Extract the key information from this text: "John called from Acme Corp. 
He wants to schedule a meeting next Tuesday at 2 PM about the Q2 project."
```

**Zero-Shot Output:**
```
Name: John
Company: Acme Corp
Action: Wants to schedule a meeting
Time: Next Tuesday at 2 PM
Topic: Q2 project
```
(Extracts info, but format might vary)

**Few-Shot Prompt:**
```
Extract information in this exact format:

Text: "Sarah from TechSolutions emailed. She needs a quote by Friday for 
the website redesign project."
Extracted:
Contact: Sarah
Company: TechSolutions
Method: Email
Action: Needs quote
Deadline: Friday
Project: Website redesign

Text: "Mike called from DesignStudio. He wants to discuss the logo design 
proposal on Monday at 10 AM."
Extracted:
Contact: Mike
Company: DesignStudio
Method: Phone call
Action: Wants to discuss
Date: Monday
Time: 10 AM
Topic: Logo design proposal

Now extract from: "John called from Acme Corp. He wants to schedule a meeting 
next Tuesday at 2 PM about the Q2 project."
```

**Few-Shot Output:**
```
Contact: John
Company: Acme Corp
Method: Phone call
Action: Wants to schedule meeting
Date: Next Tuesday
Time: 2 PM
Topic: Q2 project
```
(Follows the exact format from examples)

**Why few-shot works better:** The examples show the exact format and structure you want. Zero-shot extracts the information but might organize it differently, making it harder to process programmatically.

---

## 4. Summary / Key Takeaways

- **Zero-shot works for simple tasks:** When the AI has strong general knowledge, examples aren't always needed
- **Few-shot improves specific formats:** When you need a particular structure, style, or approach, examples guide the AI
- **Few-shot ensures consistency:** Examples help the AI match your exact requirements across multiple outputs
- **Few-shot preserves nuance:** Examples show subtle distinctions (like tone, classification criteria, formatting)
- **Compare side-by-side:** Seeing both approaches helps you understand when examples make a difference
- **Start with zero-shot, refine with few-shot:** Try zero-shot first, then add examples if you need more precision
- **Examples are investments:** Writing examples takes time, but pays off when you need consistent, specific outputs
- **Practice helps:** The more you use both approaches, the better you'll become at choosing the right one

