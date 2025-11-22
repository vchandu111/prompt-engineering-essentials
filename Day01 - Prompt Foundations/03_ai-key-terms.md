# AI Key Terms

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand core AI terminology | Learn essential terms used in AI and prompt engineering |
| 2 | Grasp concepts through simple analogies | Use everyday comparisons to understand technical concepts |
| 3 | Apply these terms in context | See how these terms relate to using AI tools effectively |

## 1. Introduction

When you start learning about AI and prompt engineering, you'll encounter many technical terms. Words like "model," "token," "inference," and "training data" might sound intimidating, but they're actually quite simple once you understand them.

Think of it like learning to drive a car. You don't need to be a mechanic to drive well, but knowing what "brakes," "accelerator," and "steering wheel" mean helps you drive better. Similarly, you don't need to be a computer scientist to use AI effectively, but understanding key terms helps you write better prompts and understand how AI works.

This guide explains the most important AI terms using simple language and everyday analogies. By the end, you'll be able to understand AI discussions and use these concepts to improve your prompt engineering skills.

## 2. Deep-Dive Explanation

### Prompt

**Simple Definition:** A prompt is the text you send to an AI model—your question, instruction, or request.

**Analogy:** Think of a prompt like an order at a restaurant. You tell the waiter what you want, and they bring it to you. In AI, you tell the model what you want, and it generates a response.

**In Context:**
- When you type "Explain quantum physics" into ChatGPT, that's a prompt
- When you ask "Write a poem about cats," that's also a prompt
- Everything you send to an AI is a prompt

**Why it matters:** The quality of your prompt determines the quality of the AI's response. Better prompts = better answers.

---

### Model

**Simple Definition:** A model is the AI system that reads your prompts and generates responses. ChatGPT, Claude, and Gemini are all examples of AI models.

**Analogy:** Think of a model like a very knowledgeable library. You ask it a question (your prompt), and it searches through all the books it has read (its training data) to give you an answer.

**In Context:**
- GPT-4, GPT-3.5, and Claude are different models
- Each model has been trained differently and may respond differently to the same prompt
- Models are like different experts—some might be better at certain tasks than others

**Why it matters:** Different models have different strengths. Understanding this helps you choose the right tool for your task or adjust your prompts based on which model you're using.

---

### Training Data

**Simple Definition:** Training data is all the text, information, and examples that an AI model learned from before it could answer questions.

**Analogy:** Imagine a student studying for years by reading millions of books, articles, websites, and conversations. All that reading material is like training data. The more and better books they read, the smarter they become.

**In Context:**
- AI models are trained on huge amounts of text from the internet, books, articles, etc.
- This training data teaches the model patterns, facts, language, and how to respond
- The model doesn't "remember" specific facts—it learns patterns from the data

**Why it matters:** Understanding that AI learns from training data helps you realize:
- AI knows what it was trained on (general knowledge up to its training date)
- AI doesn't know things it wasn't trained on (very recent events, private information)
- The quality of training data affects the quality of responses

---

### Inference

**Simple Definition:** Inference is the process of an AI model generating a response to your prompt. It's the AI "thinking" and producing an answer.

**Analogy:** When you ask someone a question, they think about it and then answer. That thinking-and-answering process is like inference. The AI reads your prompt, processes it, and generates a response.

**In Context:**
- Every time you send a prompt and get a response, that's inference happening
- Inference happens in real-time when you chat with AI
- The model uses patterns it learned during training to generate new text

**Why it matters:** Understanding inference helps you know that:
- AI generates responses on the spot (it's not just copying from memory)
- Each response might be slightly different, even to the same prompt
- The AI is creating new text based on patterns, not retrieving stored answers

---

### Bias

**Simple Definition:** Bias in AI refers to unfair or inaccurate assumptions that the model might make, often reflecting biases present in its training data.

**Analogy:** If a student only learned from textbooks written in the 1950s, they might have outdated or biased views about certain topics. Similarly, if an AI model was trained on biased data, it might produce biased responses.

**In Context:**
- Bias can show up as stereotypes, unfair assumptions, or outdated information
- For example, a model might assume all doctors are men or all nurses are women (gender bias)
- Bias can also mean the model favors certain perspectives or information sources

**Why it matters:** Being aware of bias helps you:
- Recognize when AI responses might be unfair or inaccurate
- Write prompts that ask for balanced, fair perspectives
- Verify important information rather than trusting AI blindly

---

### Token

**Simple Definition:** A token is a small unit of text that an AI model processes. It can be a word, part of a word, or a punctuation mark.

**Analogy:** Think of tokens like puzzle pieces. A sentence is broken into tokens (pieces), and the AI processes each piece to understand the whole picture. Just like you read words one at a time, AI reads tokens.

**In Context:**
- The word "hello" might be 1 token
- "ChatGPT" might be 2 tokens: "Chat" + "GPT"
- A long prompt might be hundreds or thousands of tokens
- Many AI tools have token limits (e.g., "this conversation can handle 4,000 tokens")

**Why it matters:** Understanding tokens helps you:
- Know why there are character/word limits in AI tools
- Understand that longer prompts use more tokens
- Realize that very long conversations might hit token limits

---

### Hallucination

**Simple Definition:** Hallucination is when an AI confidently provides information that is incorrect, made up, or doesn't exist.

**Analogy:** It's like when someone confidently tells you a "fact" that sounds believable but is completely wrong. The AI isn't trying to lie—it's generating text that seems plausible based on patterns, even if it's not true.

**In Context:**
- AI might invent fake quotes, statistics, or historical events
- It might create citations to papers that don't exist
- It happens because AI generates text based on patterns, not verified facts

**Why it matters:** Understanding hallucination helps you:
- Always verify important information from AI
- Not trust AI blindly, especially for facts, dates, or citations
- Write prompts that ask for sources or verification when needed

## 3. Examples

### Example 1: Understanding Tokens

**Scenario:** You're writing a prompt and wondering why there's a character limit.

**Explanation:**
- Your prompt "Write a story about a cat" might be 5-6 tokens
- A longer prompt with 500 words might be 600-700 tokens
- If the AI tool has a 4,000-token limit, you can send prompts and have conversations up to that limit
- Once you hit the limit, you need to start a new conversation

**Practical Tip:** If you're hitting token limits, try:
- Making your prompts more concise
- Starting a new conversation for a new topic
- Summarizing previous context instead of including everything

---

### Example 2: Understanding Bias

**Scenario:** You ask an AI "Tell me about great scientists" and notice it only mentions men.

**What's happening:**
- The training data might have had more examples of male scientists
- The model learned this pattern and might default to it
- This is a form of gender bias

**How to address it:**
- Write a more specific prompt: "Tell me about great scientists, including both men and women from diverse backgrounds"
- Be aware that AI might have biases and verify important information
- Use prompts that explicitly ask for diverse perspectives

---

### Example 3: Understanding Inference

**Scenario:** You ask the same question twice and get slightly different answers.

**What's happening:**
- The AI is generating responses through inference each time
- It's not retrieving a stored answer—it's creating new text
- Small variations are normal because the model generates new text each time

**Practical Tip:**
- For important tasks, you might want to regenerate responses to see different options
- Don't expect identical responses every time—small variations are normal

---

---

### Example 5: Understanding Training Data Limitations

**Scenario:** You ask about a news event that happened last week, and the AI doesn't know about it.

**What's happening:**
- The model was trained on data up to a certain date
- It doesn't know about events after its training cutoff
- It can't access the internet in real-time (unless specifically enabled)

**How to handle it:**
- Be aware of the model's knowledge cutoff date
- For recent events, verify information elsewhere
- Some AI tools have web search capabilities—use those for current information

## 4. Summary / Key Takeaways

- **Prompt:** The text you send to an AI—your question or instruction
- **Model:** The AI system that processes your prompts and generates responses (like ChatGPT or Claude)
- **Training Data:** All the text and information the AI learned from before it could answer questions
- **Inference:** The process of the AI generating a response to your prompt in real-time
- **Bias:** Unfair or inaccurate assumptions the AI might make, often from biased training data
- **Token:** A small unit of text (word or part of word) that AI processes—used to measure prompt/conversation length
- **Hallucination:** When AI confidently provides incorrect or made-up information
- **Understanding these terms helps you:** Write better prompts, understand AI limitations, use AI tools more effectively, and recognize when to verify information

