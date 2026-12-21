# Experiment 02 - Exploring the embeddings of the Shakespeare model

The goal was to open the checkpoint from experiment 01 and see what the model had learned in its embedding table (`wte`), without modifying or retraining anything.

## Method
- Loaded `ckpt.pt` (best checkpoint, step 1750) and listed every weight tensor with its shape.
- Took the `wte` matrix (65 × 384): one 384-dimensional vector per character.
- Computed the cosine similarity between every pair of characters and looked up the 5 nearest neighbors of a few of them.

## Observed architecture
| Tensor | Shape | What it is |
|---|---|---|
| wte | (65, 384) | per-character embedding |
| wpe | (256, 384) | per-position embedding |
| attn.c_attn | (1152, 384) | Q, K, V stacked together (3 × 384) |
| attn.c_proj | (384, 384) | attention output projection |
| mlp.c_fc | (1536, 384) | 4× expansion |
| mlp.c_proj | (384, 1536) | compression back to 384 |
| ln_1, ln_2, ln_f | (384,) | LayerNorm |

- 6 blocks with identical structure (h.0 to h.5), each with its own values.
- No separate `lm_head`: weight tying (it shares the matrix with `wte`).
- No bias (`bias=False`).
- Total: ~10.7M parameters.

## Results (neighbors by cosine similarity)

'a' -> A 0.29, o 0.21, e 0.20, i 0.18, u 0.13
'e' -> a 0.20, i 0.18, o 0.17, E 0.11, y 0.08
'A' -> O 0.35, B 0.33, U 0.32, T 0.30, M 0.29
't' -> T 0.32, c 0.15, d 0.14, n 0.14, s 0.14
'.' -> ? 0.52, ; 0.51, ! 0.50, : 0.49, , 0.39
'\n' -> . 0.27, 3 0.22, ' ' 0.20, ? 0.19, ; 0.19
'z' -> Z 0.38, x 0.35, $ 0.35, & 0.35, v 0.29


## Observations
- It grouped vowels with vowels (and with their matching uppercase letter).
- It grouped uppercase letters with uppercase letters (character names).
- It formed a group of consonants.
- It built a group of punctuation marks.
- Some characters we could call "rare" were all grouped together (because they appear very little in the plays).

Nobody gave the model the categories "vowel", "uppercase" or "punctuation".
It inferred them entirely on its own, by observing how each character is used in the text (this is known as the distributional hypothesis: meaning comes from the context of use).

Related: OpenAI's "sentiment neuron" (Radford et al., 2017), where a character-level model trained only to predict Amazon reviews developed a neuron that detected sentiment without labels.

## Conclusion
This mainly answers my question from the previous experiment about how the model could represent abstract concepts if they had never been defined to it. The experiment run by OpenAI had this same effect and showed how, when exposed to large amounts of data, a model can come to infer the relationship between certain parameters and some abstract concepts associated with them, such as anger, frustration or sadness. The question was how it could learn that Romeo and Juliet is a love story, and this may come from the fact that the word "love" ends up close to "passion", and also to "Juliet", "tragedy" or "Shakespeare".
