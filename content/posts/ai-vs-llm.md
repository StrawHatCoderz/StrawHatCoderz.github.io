---
title: "I thought ChatGPT was a model. Turns out I had no idea."
date: 2026-12-17
tags: ["ai", "llm"]
draft: false
---

Someone asked me, "What's the difference between AI and an LLM?"

And I was like... wait, those two are *different*? Ooooo.

![Man squinting at a sheet of paper](/images/paper.jpg)

This was while I was using ChatGPT every day and quietly thinking of myself as an AI engineer. In my head, ChatGPT was one model, Claude was one model, Gemini and DeepSeek were some more models.

So I started digging. And digging. And digging, until I hit statistics and probability.

![Miner giving up just before reaching the diamonds](/images/diamonds.jpg)

[Original art by Dum](https://knowyourmeme.com/memes/never-give-up-digging-for-diamonds)

"This is where I start," I thought. "One playlist, one month, and then I'm the boss."

I opened the statistics series. It was boring, I was sleepy, and I couldn't see how any of it was related to AI.

![Chef Skinner reading a letter](/images/letter.png)

Then I saw a reel where a guy described my exact problem. If you insist on learning from the most basic layer up, there's always another layer below it. It takes forever, and nothing ever tells you "this is the end, you can start building now." That's where I came across the **onion peel framework**: start from the outside, with what you already know, and peel one layer at a time.

That's the base for this series. We'll go from LLMs to RAG, building AI apps, testing them, deploying them, and some side topics I haven't planned yet. The loop is simple:

**Read → Build → Get quick feedback → Repeat**

This first post peels two layers: **the LLM** and **the harness** (yeee, new word). By the end, we'll run a local model with and without a harness and see the difference ourselves. If you already know that difference, you can skip this one.

## First, AI vs LLM

AI is the big field: getting computers to do things that seem to need intelligence. Face unlock is AI. Your spam filter is AI.

An LLM (large language model) is one kind of AI, built for language.

And ChatGPT, Claude, Gemini? Those are products. Each one is an app with one or more models inside it, plus a lot of software around them. (Some of those names are also used for the model families, which doesn't help.)

## So what's an LLM?

An LLM is a model trained on a huge amount of text. You give it some text, it predicts the next small piece (a token), adds it, and predicts again. Do that a few hundred times and you have an answer.

But wait. Ask yourself:

- Does it remember what you asked it five minutes ago?
- Does it know whether its answer is actually true?
- Does it know today's date?
- Can it google tonight's match score?
- Can it open a file on your laptop?
- Can it run the code it just wrote?
- Can it send that email it just drafted?

By itself, **no**. It's Gajini. Every call, it wakes up with no memory, and all it knows about your situation is whatever notes you hand it.

So how does ChatGPT do half of these things?

## That's the harness

The harness is the software around the model. It writes the notes for Gajini.

- **Memory?** The harness sends your previous messages again with the new one.
- **Today's date?** The harness puts it in the prompt.
- **Match score?** The model asks for a search, the harness runs it and hands back the result.
- **Files, code, email?** Same thing. The model *requests*, the harness *does*.

(And "is it true?" No harness fully fixes that one. It can give the model better sources, but the model can still be wrong.)

![Two circles: the LLM sits inside the harness](/images/llm-harness.svg)

Take Claude Code. You type a message. Claude Code adds its instructions, context about your project, and the list of tools it has, then sends all of it to the model. The model says "I want to read this file." Claude Code checks whether that's allowed, asks you if needed, reads the file, and sends the contents back. This goes round until there's an answer for you.

So, in one line: **your prompt + what the harness adds → LLM → harness → you.**

Context, tool calls, MCP: those are the next layers of the onion. Today it's just these two.

## Let's build it

Throughout this series we'll build **Professor**, an assistant that explains financial topics. Today it's a baby. You need [Ollama](https://ollama.com) and two commands:

```bash
ollama pull qwen3:8b
pip install ollama
```

### Without a harness

```python
import ollama

def ask(question):
    response = ollama.chat(
        model="qwen3:8b",
        messages=[{"role": "user", "content": question}],
    )
    return response.message.content

print(ask("My name is Umar and I want to learn about SIPs."))
print(ask("What's my name, and what did I want to learn?"))
```

Run it. The second call has no idea who you are. Hello, Gajini.

### With a (very small) harness

```python
import ollama

messages = [{
    "role": "system",
    "content": (
        "You are Professor, a patient teacher of personal finance basics. "
        "Explain in simple words with one everyday example. "
        "If you are not sure, say so. Do not give personalised investment advice."
    ),
}]

def ask(question):
    messages.append({"role": "user", "content": question})
    response = ollama.chat(model="qwen3:8b", messages=messages)
    answer = response.message.content
    messages.append({"role": "assistant", "content": answer})
    print(f"\nYou: {question}\nProfessor: {answer}")

ask("My name is Umar and I want to learn about SIPs.")
ask("What's my name, and what did I want to learn?")
```

Same model. Same questions. Now it remembers.

We didn't train anything or make the model smarter. We added a system prompt and a Python list. That list is your first harness.

## What to take from this

1. AI is the field. An LLM is one kind of AI. ChatGPT is a product.
2. An LLM takes text in and gives text out. That's all it does.
3. Memory, tools, files, search: that's the harness.
4. When an AI app does something impressive, ask: **was that the model, or the harness?**

Professor can talk now, but ask it to calculate what ₹5,000 a month becomes in 10 years and it'll do the maths in its head, possibly wrong. Next layer: we give it a calculator.
