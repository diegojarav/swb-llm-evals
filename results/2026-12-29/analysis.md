# Eval boards: what the numbers support

Source: saved responses. Reasoning board updated 2026-12-29T08:01:54.418Z, latency board updated 2026-12-29T15:00:08.926Z.

## Reasoning eval

| Provider | Runs | Correct answers | Accuracy | 95% interval, answers | Items always passed | 95% interval, items | Cut off | Reasoning share | Time to answer | Cost / 1,000 correct |
|---|---|---|---|---|---|---|---|---|---|---|
| groq | 14 | 84/84 | 100.0% | 95.6% to 100.0% | 6/6 | 61.0% to 100.0% | 0 | 89.2% | 0.4 s | $0.08 |
| cerebras | 14 | 83/84 | 98.8% | 93.6% to 99.8% | 5/6 | 43.6% to 97.0% | 0 | 89.2% | 0.2 s | $0.10 |
| gemini | 14 | 84/84 | 100.0% | 95.6% to 100.0% | 6/6 | 61.0% to 100.0% | 0 | 97.9% | 2.2 s | $2.37 |
| nvidia | 14 | 83/84 | 98.8% | 93.6% to 99.8% | 5/6 | 43.6% to 97.0% | 0 | 98.7% | 8.5 s | no published price |

Both intervals are Wilson intervals. The answer-level one treats every answer as independent, which it is not: the same 6 items repeat every run. The item-level one counts an item as passed only if it was right every time, and is the one to quote for a claim about ability.

Items that separate providers: date-interval, strict-format.

## Latency board

| Provider | Thinking in the ping | Samples | Success | First token (median / P90) | Complete short answer (median / P90) | Pings cut off at the cap | Tokens per second | Samples behind the P90 |
|---|---|---|---|---|---|---|---|---|
| cerebras | on | 28 | 28/28 (87.9% to 100.0%) | 177 / 274 ms | 211 / 315 ms | 0 | 2377 | 3 |
| groq | on | 28 | 28/28 (87.9% to 100.0%) | 347 / 537 ms | 505 / 690 ms | 0 | 687 | 3 |
| gemini | on | 28 | 28/28 (87.9% to 100.0%) | 3304 / 3701 ms | 3549 / 3928 ms | 0 | 315 | 3 |
| nvidia | off | 28 | 28/28 (87.9% to 100.0%) | 249 / 1011 ms | 1850 / 6164 ms | 0 | 54 | 3 |

Ping method version 3, output cap 1000 tokens (thinking included). A cut-off ping's time is when the tokens ran out, not the time to a complete answer.

A P90 from fewer than 29 samples has no proper 95% interval: read it as "the two or three slowest requests", not as a stable figure.

## Where the two boards disagree

- By first token: cerebras < nvidia < groq < gemini
- By complete short answer: cerebras < groq < nvidia < gemini
- By complete answer with thinking on: cerebras < groq < gemini < nvidia
