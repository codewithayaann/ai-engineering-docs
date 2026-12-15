# Tokens & Tokenization

> **AI Engineer series, Day 1: How to count and cut tokens**
>
> An LLM never reads your words. It reads **tokens**. Tokens decide what fits in the model's memory, how fast it answers, and how much you pay. This lesson explains what tokens are and gives you 8 practical steps to count them and cut them.

---

## 1. What Is a Token?

A **token** is a small piece of text that the model works with. It can be a whole word, part of a word, a space plus a word, a punctuation mark, or a piece of an emoji.

```text
"Bengaluru"   →   [ "Ben" ][ "galu" ][ "ru" ]      (example split)
"Hello world" →   [ "Hello" ][ " world" ]
```

The model never sees the letters. Every token is swapped for a number from the tokenizer's vocabulary, and the model only works with those numbers.

```mermaid
flowchart LR
    A["Your text<br/>Bengaluru"] --> B[Tokenizer]
    B --> C["Tokens<br/>Ben · galu · ru"]
    C --> D["Token IDs<br/>[3842, 7810, 581]"]
    D --> E[LLM]
    E --> F["Output token IDs"]
    F --> G[Tokenizer decode]
    G --> H["Reply text"]
```

> **Note:** the splits and IDs above are examples. Real splits depend on the tokenizer, and each model family has its own.

### Why not just use words or letters?

| Approach | Problem |
|---|---|
| Letters | Sequences get very long, so the model is slow and sees little at once |
| Whole words | The vocabulary would be huge and every new word or typo would be unknown |
| **Subword tokens** | A balance: common words are 1 token, rare words split into known pieces |

Most modern tokenizers use a method called **Byte Pair Encoding (BPE)** or a close relative. They start from bytes and repeatedly merge the most common pairs into new tokens.

---

## 2. Why Tokens Matter to an AI Engineer

Tokens touch three things you care about in production:

```mermaid
flowchart TD
    T[Tokens] --> L["Limit<br/>what fits in the context window"]
    T --> C["Cost<br/>you are billed per token"]
    T --> S["Speed<br/>more tokens = slower response"]
```

### 2.1 The context window is a token budget

Every model has a maximum number of tokens it can handle in one request: the **context window**. Everything you send and everything it writes back must fit inside it.

```text
context window  =  system prompt
                 + chat history
                 + retrieved documents
                 + user question
                 + the model's answer
```

When the input is too big, one of two things happens, depending on the app and provider:

- The app drops the oldest messages, so the bot "forgets".
- The API rejects the call with a context-length error.

### 2.2 You pay per token, in and out

Providers bill **input tokens** (what you send) and **output tokens** (what the model writes), usually at different prices. Output is often more expensive per token.

```text
cost = input_tokens × input_price + output_tokens × output_price
```

### 2.3 Text type changes the count

The same meaning can cost very different token counts:

| Text | Typical effect |
|---|---|
| Plain English | Fewest tokens per word |
| Hindi / other non-Latin scripts | Often more tokens for the same sentence |
| Code, JSON, URLs | Symbols and spacing add tokens |
| Emoji | Can be several tokens each |

This is why guessing "characters ÷ 4" fails in real apps.

---

## 3. Eight Steps to Count and Cut Tokens

### Step 1: Count before sending

Use the model's own tokenizer instead of a rule of thumb.

```js
// ❌ Wrong: a guess that drifts for Hindi, code and emoji
const tokens = text.length / 4;
```

```js
// ✅ Right: the real count, with the same split the model uses
import { encoding_for_model } from "tiktoken";

const enc = encoding_for_model("gpt-4o");
const tokens = enc.encode(text).length;
enc.free();
```

| Tool | Use it for |
|---|---|
| `tiktoken` (Python and npm) | OpenAI models |
| Provider token-count endpoint | Anthropic and others that offer one |
| `usage` field in every response | The billed truth after the call |

### Step 2: Know your token limit

Leave room for the answer. Your input budget is the window minus the output you reserve.

```js
const LIMIT = 128_000;   // example: check your model's real window
const MAX_OUT = 1_000;   // room reserved for the answer
const budget = LIMIT - MAX_OUT;

if (countTokens(messages) > budget) {
  messages = trimToBudget(messages, budget);
}
```

```mermaid
flowchart LR
    A[Build messages] --> B{"tokens > budget?"}
    B -- no --> D[Send]
    B -- yes --> C[Trim history / context] --> B
```

### Step 3: Cap the output

Output tokens are billed and they slow down the reply. Set a hard cap and ask for a short format.

```js
// ❌ Uncapped: the model answers as long as it likes
await llm.chat({ messages });

// ✅ Capped
await llm.chat({ messages, max_tokens: 300 });
```

Also ask for structure: "Answer in 5 bullets" is cheaper and easier to read than "Explain".

### Step 4: Trim the system prompt

The system prompt is sent with **every** call, so every extra word is multiplied by your traffic.

```text
2,000-token system prompt × 1,00,000 calls a day = 20 crore input tokens a day
```

```js
// ✅ Lean and specific
const system = `You are a support bot.
Answer from the given policy only.
Keep replies under 5 lines.`;
```

Keep the role, the rules and the reply format. Cut repeated rules and examples the model doesn't need.

### Step 5: Shorten chat history

Sending the whole conversation makes every turn slower and more expensive, and eventually hits the limit.

| Method | How it works | Good for |
|---|---|---|
| Sliding window | Send only the last N turns | Short chats |
| Summary | Replace old turns with a short summary | Long chats |
| Saved facts | Store key facts (name, preferences) and add them each call | Assistants |

```js
const recent = history.slice(-6);
const messages = [system, { role: "system", content: summary }, ...recent];
```

The next lesson (Day 2: chat memory) goes deeper on this.

### Step 6: Send less context

Don't paste whole documents. Retrieve only the parts that answer the question.

```js
// ❌ An 80-page PDF on every question
const prompt = question + entirePdf;

// ✅ Only the top matching chunks
const chunks = await search(question, 5);
const prompt = question + "\n\n" + chunks.join("\n\n");
```

### Step 7: Reuse the fixed part

Many providers can cache a **repeated prompt prefix** and bill it cheaper or answer faster. Caching only works when the start of the prompt stays identical, so put fixed text first and changing text last.

```mermaid
flowchart LR
    A["1. Rules<br/>never change"] --> B["2. Tools / docs<br/>rarely change"] --> C["3. User question<br/>always new"]
```

Check the response's usage details for cached-token counts to confirm it works.

### Step 8: Log tokens per request

You can't cut what you don't measure. Log usage from every response, tagged by feature.

```js
const res = await llm.chat(req);
log({
  feature: "summary",
  userId,
  input: res.usage.prompt_tokens,
  output: res.usage.completion_tokens,
});
```

Then alert when tokens per request or per feature suddenly jump.

---

## 4. Quick Reference

| Step | What to do | Key tool |
|---|---|---|
| 1 | Count before sending | tokenizer |
| 2 | Know your limit | input budget = window − output |
| 3 | Cap the output | `max_tokens` |
| 4 | Trim the system prompt | short role, rules, format |
| 5 | Shorten chat history | last N turns + summary |
| 6 | Send less context | top-k chunks |
| 7 | Reuse the fixed part | fixed prefix first |
| 8 | Log tokens per request | `usage` fields |

---

## 5. Common Mistakes

- Estimating tokens from characters instead of counting them.
- Filling the whole context window with input, so the answer is cut off.
- Forgetting that output tokens are billed too.
- Sending the same long system prompt and full history on every call.
- Not logging usage, so a cost spike can't be traced to a feature.

---

## 6. Interview Questions

**Q: What is a token, and why don't LLMs just use words?**
A token is a piece of text mapped to a number in the tokenizer's vocabulary. Subword tokens keep the vocabulary small while still handling rare words and typos by splitting them into known pieces.

**Q: What happens when a prompt is longer than the context window?**
Either the application trims it (often dropping old messages) or the API returns a context-length error. A good system checks the token count before sending and trims deliberately.

**Q: How would you reduce LLM cost without changing the model?**
Count tokens, cap output with `max_tokens`, shorten the system prompt, trim history, send only relevant chunks, keep a stable prefix for caching, and log usage per feature to find the biggest spenders.

**Q: Why can the same sentence cost more in Hindi than in English?**
Tokenizers are trained mostly on certain text. Scripts and languages that appear less often get split into more, smaller tokens.

---

## Next Lesson

**Day 2: Chat memory**: why a chatbot forgets your name after 20 messages, and three ways to fix it.

> Made for the **AI Engineer** series by [@_codewithayaan](https://www.instagram.com/_codewithayaan/).
