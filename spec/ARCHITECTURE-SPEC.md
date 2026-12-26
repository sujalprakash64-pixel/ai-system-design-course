# [Your app name]: Architecture Spec

[One line: who it helps and what it does.]

> Example: CollegeBuddy answers campus questions for 20,000 students.

**Author:** [your name] · **Date:** [month and year] · **Walkthrough:** [link to your 2-minute video]

![Architecture board](architecture.png)

> How to use this file: fill one section after each lesson. Replace everything inside [brackets]. When you finish, delete every line that starts with `>`.

---

## 1. Problem, users and the naive design

| Question | My answer |
|---|---|
| Who uses it, and for what? | [ ] |
| Daily users today | [ ] |
| Daily users in one year | [ ] |
| The simplest design that works | [ ] |
| What breaks first, and how the user feels it | [ ] |

> Example: 100 students today, 20,000 in a year. Browser → backend → LLM → database. First problem: students wait 8 seconds in silence, so I stream the answer.

## 2. Latency targets

| Target | My number |
|---|---|
| Time to first token (TTFT) | [ ] s |
| Time per output token (TPOT) | [ ] s |
| Tokens in a normal answer | [ ] |
| Total time = TTFT + answer tokens × TPOT | [ ] s |

> Example: 0.5 + 200 × 0.02 = 4.5 s. The student reads while the rest is being written.

## 3. Token budget

| Part of the prompt | Tokens |
|---|---|
| Fixed instructions and examples | [ ] |
| Chat history | [ ] |
| New message | [ ] |
| **Total prompt** | [ ] |
| **Answer** | [ ] |

If the first word is slow, I will shorten: [ ]

> Example: 4,200 fixed + 600 history + 200 new = 5,000 tokens in, 200 tokens out.

## 4. GPU memory plan

Do this even if you use an API. It shows that you understand the cost behind it.

| Step | My number |
|---|---|
| Model | [ ] |
| Model weights | [ ] GB |
| KV cache per token = 2 × layers × KV heads × head size × bytes | [ ] KB |
| Tokens in one chat | [ ] |
| KV cache for one chat | [ ] GB |
| Memory left on one GPU | [ ] GB |
| **Chats that fit** | [ ] |

> Example: Llama 3.1 8B. 16 GB of weights, 128 KB per token, 4,096 tokens per chat = 0.54 GB. 54 GB left ÷ 0.54 = 100 chats.

## 5. Serving plan

| Decision | My choice | Why |
|---|---|---|
| API, or my own GPUs | [ ] | [ ] |
| Serving engine (vLLM, SGLang) | [ ] | [ ] |
| Longest chat allowed | [ ] tokens | [ ] |
| Chats per GPU after paging | [ ] | [ ] |

> Example: vLLM, because it gives continuous batching and paging together. Longest chat 16K tokens. 96 chats per GPU with paging, 25 without it.

## 6. Backend

| Part | My choice | Why |
|---|---|---|
| Streaming | [ ] | [ ] |
| Request limit per user (RPM) | [ ] | [ ] |
| Token limit per user (TPM) | [ ] | [ ] |
| Database | [ ] | [ ] |
| Memory for long chats | [ ] | [ ] |
| Retry rule | [ ] | [ ] |

> Example: SSE, because only the server talks. 20 requests and 40,000 tokens a minute. Postgres with PgBouncer. Summary + last 4 turns. Retry only before the first token is shown.

## 7. Cost plan

| Step | ₹ per month |
|---|---|
| Bill with no savings | [ ] |
| + exact and semantic cache | [ ] |
| + model routing | [ ] |
| + prefix cache | [ ] |
| **Total saved** | [ ] % |

- My guard for the semantic cache: [ ]
- My fallback model and timeout: [ ]

> Example: ₹25.1 lakh → ₹5.9 lakh, 76.5% saved. Guard: numbers, dates and user must match. Fallback after a 2-second timeout. The breaker opens after 3 failures.

## 8. Safety, capacity and trade-offs

**Safety**

| Shield | My plan |
|---|---|
| Guardrails: what I block going in and coming out | [ ] |
| Tracing: one request ID across every box | [ ] |
| Evals: how many golden questions, and when I run them | [ ] |

**Capacity** (copy from the Sheet, tab Capacity M8, column "Your app")

| Step | My number |
|---|---|
| Prompts per day | [ ] |
| Prompts per second at peak | [ ] |
| Chats in flight at peak | [ ] |
| The wall I hit first: prefill, decode or memory | [ ] |
| GPUs to rent, with spares | [ ] |
| GPU rent per month | ₹ [ ] |
| Same traffic on a small-model API | ₹ [ ] |
| **My choice** | [ ] |

> Example: 1 lakh prompts a day, 3.5 per second at peak, 15.6 chats in flight. Prefill is the first wall. 2 GPUs cost ₹4.1 lakh a month and the small-model API costs ₹3 lakh, so I start with the API.

**Trade-offs**

| Knob | What I chose | What I gave up |
|---|---|---|
| Quality | [ ] | [ ] |
| Cost | [ ] | [ ] |
| Latency | [ ] | [ ] |
| Safety | [ ] | [ ] |

- What breaks if traffic grows 10×: [ ]
- Why I did not start with fine-tuning: [ ]

> Example: I route 75% of prompts to a small model. This cuts the bill, but a few hard questions get a weaker answer.
