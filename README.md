# LLM Inference Optimization

A model that feels slow does not get used, no matter how good the answers are. I learned that the hard way when a system I was running sat at about 2.8 seconds per response and users started working around it instead of with it.

This repo documents how I brought that down to about 1.6 seconds. No single trick did it. The win came from stacking four boring, measurable improvements and checking quality after every one.

## The result

- **Before:** ~2.8s typical response latency
- **After:** ~1.6s typical response latency
- **Quality:** checked against a fixed evaluation set after each change, so speed never quietly bought itself with worse answers

## What I changed

### 1. Semantic caching

Many user questions are near-duplicates of questions someone already asked. I cached answers by meaning, not exact wording, so a rephrased question could reuse a previous result. The important part was the threshold: too loose and users get answers to questions they did not ask, too tight and the cache never hits. I tuned it against real query pairs and kept a clear rule for when a cached answer is allowed to be served.

### 2. Quantization

I moved inference to lower-precision weights where the quality impact was negligible for our use case. Smaller weights meant faster loading, less memory pressure, and more headroom to serve concurrent requests on the same hardware. I validated this with side-by-side outputs before trusting it, because quantization problems tend to show up as subtle quality drift rather than obvious failures.

### 3. Dynamic batching

Requests rarely arrive evenly. Dynamic batching let me group requests that arrived close together and process them more efficiently, instead of paying full overhead for every single call. The tuning work was in the wait window: long enough to form useful batches, short enough that nobody felt the queue.

### 4. Token optimization

I audited what we were actually sending to the model. Prompts had accumulated instructions, examples, and retrieved context that no longer earned their tokens. Trimming redundant context, tightening instructions, and capping output length where long answers added no value cut both latency and cost at the same time.

## How I measured it

- Tracked latency end to end, not just model time, because retrieval and network hops were part of what users felt.
- Changed one thing at a time and re-measured, so I knew which lever actually moved the number.
- Kept a quality check in the loop: a fixed set of representative questions reviewed after each optimization.
- Watched tail latency as well as the typical case. A fast average with a slow worst case still feels broken.

## What I learned

- Profile before you optimize. My first guesses about the bottleneck were wrong, and the measurements were not.
- Caching is a product decision, not just an engineering one. Someone has to decide when a reused answer is acceptable.
- Token discipline is ongoing. Prompts grow back unless someone owns them.
- Users notice the difference between 2.8s and 1.6s more than any benchmark suggests. It is the difference between waiting on a tool and working with one.

## Background

This work came from enterprise AI/ML systems I have led for 1,500+ users, as part of 8-12 production solutions delivered with teams of 6-8 engineers. Client code and data are not included here; the approach and numbers are mine to share.

## Contact

Adam Ehsan - Sacramento, CA (remote, US)
LinkedIn: https://www.linkedin.com/in/adam-ehsan-840914451
Email: adamehsan62@gmail.com
