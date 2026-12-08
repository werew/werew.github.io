---
title: "Two Paragraphs Is All It Takes to Steal a Watermark's Secret Key from 🤗 Transformers"
description: "transformers ships a watermark for LLM output driven by a secret key. About 500 tokens of text are enough to recover the whole key set and forge text the owner's own detector accepts."
date: 2026-12-07
categories: ['AI Security']
tags: ['AI', 'Watermarking', 'Cryptography']
img_path: ""
math: true
image:
    path: "/synthid-key-recovery-banner.png"
---
Watermarking has become more and more ubiquitous in LLM-land, for reasons of regulatory compliance, to prove content origin, enforce accountability and transparency.
It works by embedding an invisible statistical signal into AI-generated text which can later be used to verify if a text was producesd by a given model/provider.
Among all algorithms, SynthID-Text seems to be the most widely adopted (currently by both Google and [Anthropic](https://www.anthropic.com/news/claude-text-watermark)).
And of course, Hugging Face's [`transformers`](https://github.com/huggingface/transformers), probably the most widely used library for models definitions, also ships a feature for watermarking models output using SynthID-text.

In fact, not too long ago, [Google's own page](https://web.archive.org/web/20261112145226/https://ai.google.dev/responsible/docs/safeguards/synthid) about SynthID-Text suggested using `transformers`:
> A production-grade implementation of SynthID Text is available in the Hugging Face Transformers v4.46.0+, which you can try out in the official SynthID Text Space. A reference implementation is also available on GitHub that may be useful for open source maintainers and contributors looking to bring this technique to other frameworks.

In short: a secret key steers token selection just enough that a detector holding the same key can later tell if some text was watermaked. 
And, most importantly, **only the key holder is supposed to be able to produce or detect the watermark**.

This post shows that, due to how `transformers` implements the SynthID-Text algorithm, **about two paragraphs of text (~500 tokens) are enough to recover the complete key set**. An attacker can then write their own text and have the victim's own detector call it watermarked.

Any pipeline that watermarks a model's output using `transformers`' SynthID-Text support is affected.

## How SynthID-Text watermarking works

As the model generates each token, SynthID-Text hashes the last few tokens (the **context**) together with the candidate token and a secret key. The hash produces a pseudorandom bit, called a **g-value**, for that candidate. 
This is done for several keys, so each candidate token picks up N g-values, one per key.

![LLM probabilities and random watermarking functions for each candidate token in the vocabulary](synthid-key-recovery-gvalues.png)
_For the next token after "...my favourite tropical fruit is", each candidate gets a g-value from each keyed functions ($g_1$, $g_2$, $g_3$). Source: [Dathathri et al., Nature 2024](https://www.nature.com/articles/s41586-024-08025-4)._

The [Nature paper](https://www.nature.com/articles/s41586-024-08025-4) then picks a token through **tournament sampling**: candidates are paired off and knocked out round by round using each round's $g$ values, until one token is left. 

`transformers` does not implement that tournament. Instead, for each key in turn, [`update_scores`](https://github.com/huggingface/transformers/blob/d4804f9d76b8c071b993d813e9e87067b780cbee/src/transformers/generation/logits_process.py#L2706-L2724) directly reweights the candidate probabilities: `probs = probs * (1 + g - g_mass)`, where `g_mass` is how much probability the *current* distribution already assigns to tokens with $g=1$. A token's probability goes up if it scored 1, down otherwise.

> Example
>
> Take "mango" in the figure above. Before any key is applied $p(\text{mango}) = 0.50$ and
> 
> $$g_{mass} = p(\text{mango}) + p(\text{durian}) = 0.50 + 0.05 = 0.55$$
> 
> So mango's updated probability after $g_1$ is:
> 
> $$p(\text{mango}) = 0.50 \times (1 + 1 - 0.55) = 0.50 \times 1.45 = 0.725$$
>
> Then repeat that for all remaining keys and tokens to get the updated probabilities.
{: .prompt-info}


![Candidate token probabilities reweighted once per key, from the LM distribution to the final watermarked one](synthid-key-recovery-bias.png)
_Starting from the base LM probabilities, each key's g-values nudge the distribution toward tokens that scored 1. "mango" ends up strongly preferred because it scored 1 under two of the three keys._

The effect is the same: a token that scores well under several keys is more likely to be picked. Therefore, **watermarked text favors the tokens that score well under a set of functions only the key holder can replay**.

**Detection is simple: recompute every g-value for each token in the text and averages them all**. Because g-values are essentially just random bits, an unwatermarked token's g-value is a coin flip (no matter which key you use) so **unwatermaked text averages to about 0.5 while watermarked text's average sits measurably above 0.5**.

### How a g-value is computed

A g-value (which is a single bit) comes from hashing the context tokens, the candidate token, and the key together into a hash $h$.

Rather than turning $h$ into a bit directly, [`sample_g_values`](https://github.com/huggingface/transformers/blob/d4804f9d76b8c071b993d813e9e87067b780cbee/src/transformers/generation/logits_process.py#L2903-L2921) uses it as an index into a precomputed table of random bits built once from a seed (the **sampling table**). 
Likely because a table lookup is cheap and vectorizable.

For example, hashing the context "tropical fruit is", the candidate "mango", and key $k_1$ gives some $h$; the g-value is then `sampling_table[h mod 65536]`.

> **The hash, in detail.** It's a simple [fold](https://en.wikipedia.org/wiki/Fold_%28higher-order_function%29): starting from $h_0 = 1$, each input $x_i$ (the context tokens, then the candidate token, then the key) updates the hash as $h_i = (h_{i-1} + x_i) \cdot M + 1 \pmod{2^{64}}$, with $M = 6364136223846793005$ (the same multiplier PCG/newlib use). This is [`accumulate_hash`](https://github.com/huggingface/transformers/blob/d4804f9d76b8c071b993d813e9e87067b780cbee/src/transformers/generation/logits_process.py#L2793-L2826), documented in the library's own source as "an adapted [linear congruential generator](https://en.wikipedia.org/wiki/Linear_congruential_generator) with newlib/musl parameters." The final value is $h$.
{: .prompt-info}

## The bug: only 16 of the 64 key bits matter

`transformers` uses 64-bit keys (one for each round/layer), the default is nine 64-bit keys (aka 576-bits of entropy).  
I watermarked some text with gpt2, and then asked: if I nudge a key, does the output change?

Only the lower 16-bits of each key are actually used. Every step of the hash function is an addition or multiplicatio modulo $2^{64}$ which never move information from most significant to least significant bits.
The table lookup then takes the result modulo $2^{16}$, and all remaining higher bits are discarded.

![The key's bits and the hash output's bits, with arrows showing which ones influence which](synthid-key-recovery-key-bits.png)
_Lower bits can influence higher bits, but not the inverse. As a result bits 16–63 can only ever reach the discarded part, never the 16 bits the g-value lookup actually uses._

As a result each 64-bit key only provides only 16 bits of entropy. The default configuration using nine keys, gives 144-bits of entropy.

## Splitting the hash into a public half and a secret half

Trying 65,536 keys per layer sounds cheap already, but there's a more efficient way.   
The hash [folds](https://en.wikipedia.org/wiki/Fold_%28higher-order_function%29) its inputs **left to right**, and the key goes in **last**:

$$h = \text{hash}(\text{context} \mathbin{\Vert} \text{candidate token} \mathbin{\Vert} \text{key})$$

Thanks to this ordering we can split the whole computation into a "public" part anyone can compute (let's call this $u$) and a "secret" part that needs the key:

$$u = \text{hash}(\text{context} \mathbin{\Vert} \text{candidate token})$$

$$h = \text{hash}(u \mathbin{\Vert} \text{key})$$

![The hash pipeline split into a public half that needs only the text, and a secret half that needs the key and the table](synthid-key-recovery-public-secret.png)
_The context and candidate token fold into a bucket $u$. Only the next step needs the key. An attacker can compute $u$ for every token in a text._

Call $u$ the **bucket** a given position falls into. It depends only on the text. Adding the key afterwards turns out to be nothing more than a **[cyclic shift](https://en.wikipedia.org/wiki/Circular_shift)** of the sampling table: $g = T'[(u + k) \bmod 2^{16}]$, where $T'$ is the table with the hash's trailing multiply-and-add already baked in.   
A wrong key just shifts the table to the wrong place; the right key lines it up with the g-values the victim's generator actually favored.

> **Computing $T'$**   
>
> Take a toy table of size 8: `table = [1, 0, 0, 1, 0, 1, 1, 0]`. $T'$ is that same table out of order, at indices $(v \cdot M + 1) \bmod 8$ for $v = 0, \dots, 7$, here indices `[1, 6, 3, 0, 5, 2, 7, 4]` giving $T' = [0, 1, 1, 1, 1, 0, 0, 0]$. Every entry of `table` shows up in $T'$ exactly once, just moved to a different slot: multiplying by the odd constant $M$ modulo a power of two is always a [bijection](https://en.wikipedia.org/wiki/Bijection), so $T'$ is a relabeling of `table`, never a reshuffle that drops or duplicates bits (at the real table size, $2^{16}$, the same thing happens just with 65,536 slots instead of 8).
{: .prompt-info}

## Recovering all nine keys from ~500 tokens

Using $T'$ we can frame key recovery as a **signal alignment problem**: find the shift of the table that best matches the most common buckets. A toy version with a 32-slot table makes the mechanism easy to see:

![A toy example: bucket counts from the text, T′ (the shiftable sampling table), what shifting T′ by a candidate key looks like, and the score for every candidate shift](synthid-key-recovery-toy-shift.png)
_1: how often each bucket shows up across 60 observed tokens, with the 8 most-visited buckets marked. 2: $T'$, public since `sampling_table_seed=0` is the default. 3: "shifting $T'$ by key $k$" recolours those same counts red wherever the shifted $T'$ (shown underneath each panel) says a bucket is favoured; the score is the fraction of the 60 tokens landing on a red bucket. The wrong key colours only 5 of the 8 most-visited buckets. The real key colours all 8. 4: the same comparison repeated for all 32 candidate keys, each one condensed to a single score. The two scores from panel 3 are exactly the highlighted bars here._

To score a key we average the g-value the shifted $T'$ assigns to every observed bucket. The real key average sits above 0.5, because the victim's generator was indeed leaning toward those buckets. With a wrong key, it hovers around 0.5. 

> Scoring all 65,536 candidates this way is a **[circular cross-correlation](https://en.wikipedia.org/wiki/Cross-correlation)**, so two [FFTs](https://en.wikipedia.org/wiki/Fast_Fourier_transform) do it in one shot instead of 65,536 separate passes over the text.
{: .prompt-tip}

We can then rank candidates by how many [median absolute deviations](https://en.wikipedia.org/wiki/Median_absolute_deviation) they sit above the median score.

Run against ~500 tokens of real gpt2 output, here's the result:

![The top 12 candidate keys by score, with the real 9 keys sitting on a visible cliff above the noise floor](synthid-key-recovery-ranking.png)
_All 65,536 candidate keys scored in 0.02 seconds. The 9 real keys land at ranks 1–9._

```
 rank  candidate key      z (MADs)   is a real key?
    1           8060          8.35   YES
    2          58067          8.09   YES
    3          55289          7.59   YES
    4          23924          7.17   YES
    5           8222          7.17   YES
    6          55985          7.08   YES
    7          56373          7.00   YES
    8           9449          6.91   YES
    9          33950          6.58   YES
   10           8023          3.88   no (noise floor)

recovered the complete key set: True
```

Even without knowing how many keys the victim used, the gap between the signal and the noise floor is enough to tell.

## Forgery: now we can fool the detector

Recovered keys let an attacker write **their own** text and have the detector flag it as watermarked.   
The detector never touches the model or its probabilities: it only recomputes g-values from the text and the keys, then averages them, as described above. So the attacker's whole job is just to produce text whose tokens score well under those g-values, (and for that we can reuse `transformers`' own generation pipeline, passing the recovered keys in as `SynthIDTextWatermarkingConfig(keys=...)`).  
Because the recovered keys match the real keys' low 16 bits exactly the detector has no way to tell them apart.

I tried generating an arbitrary watermarked text using the recovered keys and it scores *higher* than the victim's own output (lol).

![Detector scores for the victim's genuine watermarked text, text forged with the recovered keys, and honest unwatermarked text as a control](synthid-key-recovery-forgery.png)
_Text forged with the recovered keys (red) scores as high as the victim's genuine output (blue). Both comfortably clear the detector's threshold, while honest text (gray) sits near zero._


## In fact, you may need no key at all

Everything above assumed the attacker knows the sampling table, which the shipped default (`sampling_table_seed=0`) makes true anyway. Suppose a deployment instead picks a random, secret seed. Does that close the hole?

No, because the key and the table never mattered separately. Only their **combination** ever touched the output: for each bucket $u$, what matters is **how many of the nine shifted tables produce a 1** there. 

Let's call this aggregate preference $S$: an attacker can estimate $S$ directly from the published text without ever separating out a key or a table, a bucket that shows up often in the output was probably a favored one. 

As proof-of-concept I ran this attack with a table of size $2^{12}$ slots (the shipped default is $2^{16}$) and on about 1200 tokens of victim text generated with a secret seed. 
$\hat{S}$ is the attacker's estimate count of how often each bucket appears in the text; $S$ is the true aggregate preference computed directly from the real keys and seed.

~1200 published tokens are spread across 4096 buckets, so most buckets are seen zero or one times. Even from that thin signal, $\hat{S}$ already correlates with the real $S$ (with correlation coefficient of 0.488).

**That correlation alone is already enough to bias a new generation toward the buckets the attacker believes are favored.**

![Detector scores for the victim's genuine text, text forged purely from a learned bucket preference, a shuffled-preference control, and honest text](synthid-key-recovery-forgery-keyless.png)
_With no key, no table, and no seed, text forged from the learned preference (red) still clears the detector's threshold, scoring far above honest text (gray). The shuffled-preference control (also gray) is what proves it: identical forging machinery, just with the learned preference randomly reordered, and it falls flat._

```
text, scored by the victim detector (true keys+seed)   mean g        z  verdict
victim's own output                                    0.6996    41.16  WATERMARKED
FORGED from the learned preference                     0.6626    21.64  WATERMARKED
forged with SHUFFLED preference (control)              0.5027     0.36  clean
honest unwatermarked text (control)                    0.5084     1.11  clean
```

*The shuffled-preference control runs the identical forging machinery, but with the learned preference randomly reordered first. It is to show that if forgery only succeeds with the real preference and fails with the shuffled one, the thing fooling the detector is the learned signal, not some artifact of the setup.*

With no key, no table, no seed we are still able to forge arbitrary text and fool the detector. 
The cost that scales with table size is how much text you need to collect: the number of buckets grows with the table, and 

This attack however needs about one observed token per bucket to get a usable estimate. With a sampling table of size $2^{16}$ that's ~50k tokens of text.

## Where this stands

Everything above was checked against commit [`d4804f9`](https://github.com/huggingface/transformers/blob/d4804f9d76b8c071b993d813e9e87067b780cbee/src/transformers/generation/logits_process.py#L2592) (`transformers` 5.21.0.dev0). As of this writing, that code is unchanged. The root cause is [here](https://github.com/huggingface/transformers/blob/d4804f9d76b8c071b993d813e9e87067b780cbee/src/transformers/generation/logits_process.py#L2920-L2921): 
the code derives each g-value as `sampling_table[hash mod 2**16]`, where the original algorithm specifies a proper **[pseudorandom function](https://en.wikipedia.org/wiki/Pseudorandom_function_family)**, and it folds the key in *after* hashing the candidate token rather than before.

The fix is the construction that the original paper already describes: a keyed PRF with the key mixed in *first*, and the inputs tagged by layer so different uses can't collide, for example `HMAC(key, layer ‖ ngram)`. Notably, [DeepMind's own reference implementation already did that](https://github.com/google-deepmind/synthid-text/pull/32).

If you are using `transformers` watermarking code you can partially mitigate this issue by:
- picking a random seed for the sampling table
- using a very large number of layers (30 or more) 

Before writing this up, I wrote to Hugging Face's security team but received no reply. To my knowledge there are no earlier public report of key recovery against this implementation. Related academic work on SynthID-Text ([watermark stealing from black-box queries](https://www.sri.inf.ethz.ch/blog/probingsynthid), [score-ratio attacks](https://arxiv.org/abs/2610.27653)) gets at spoofing and scrubbing through the detector's statistics, over many queries, without touching the hash construction directly. This attack is narrower and cheaper: it reads the keys straight off a couple of paragraphs of output, because the implementation leaks them by construction.

## Caveats

A few things:

- **Scope.** This is specific to the `transformers` port's hash construction, not the SynthID-Text method itself, and I haven't checked other implementations.
- **I didn't use `transformers` own detector.** `transformers` ships only the raw building blocks (`SynthIDTextWatermarkLogitsProcessor`) plus a separately-trained `BayesianDetectorModel` that needs learned weights. Instead I used the paper's mean-g test. Attack A would still work using `transformers` detector (as it recovers the full key), attack B might be more fragile using the trained detector.

## The code

A runnable proof of concept walking through every step above is available as a [Colab notebook](https://colab.research.google.com/drive/1MLjh6oKz7uj2rkblfhN0AzUzdbWWAVqq?usp=sharing).
