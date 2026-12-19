# Experiment 01 - Character-level Shakespeare (nanoGPT)

This first experiment consisted of running nanoGPT (Karpathy) without modifications, in order to see the full cycle of an LLM (from data to training to generation) before writing my own version.

## Hardware
- GPU: NVIDIA RTX 3090 24 GB VRAM
- OS: Ubuntu 26.04
- Software: PyTorch with CUDA, Python 3.12 (uv)

## Data
- Dataset: Tiny Shakespeare (~1 MB, ~1.1 million characters)
- Character-level tokenization: vocabulary of 65 symbols
- Split: 90% train / 10% validation
- Stored as uint16 integers (train.bin, val.bin)

## Model
| Parameter       | Value  | Meaning                                        |
|-----------------|--------|------------------------------------------------|
| n_layer         | 6      | stacked transformer blocks                     |
| n_head          | 6      | attention heads per block                      |
| n_embd          | 384    | dimension of each token's vector               |
| block_size      | 256    | context: characters seen to make a prediction  |
| batch_size      | 64     | sequences processed in parallel per step       |
| dropout         | 0.2    | regularization against memorization            |
| learning_rate   | 1e-3   |                                                |
| max_iters       | 5000   |                                                |
| Parameters      | ~10.7M |                                                |

## Results
- Initial loss: 4.17 (= ln 65, essentially random guessing)
- **Best checkpoint: step 1750: train 1.1044, val 1.4661**
- Final (step 5000): train 0.6221, val 1.7042
- Speed: ~28.5 ms per step, with 64 × 256 = 16,384 tokens/step, roughly 575k tokens/s
- MFU: ~13%

## Overfitting
From step 1750 onward, the train loss kept going down. However, the val loss started to rise. The model went from learning general patterns to memorizing the training set. nanoGPT only saves the checkpoint when the val loss improves, so the final model is the one from step 1750.

## Generation
The output was in English. I can point out grammatical errors: for instance, exclamations that should be written "Ah" or "Oh", with the h at the end, were sometimes written with the h at the beginning. Along the same lines, it would sometimes write a sentence that sounds Shakespearean but has no meaning, such as "How doth be made the good farewell?"
There are also some words that it clearly invented, probably by mixing up patterns from real words. One example is "barken", which doesn't exist and most likely came from trying to combine words like "bark" or "hearken". I was particularly surprised that it keeps the format of a play: names in capital letters, a colon, and then a line break.
Another thing worth noting is how it mixes characters from different plays. An interaction between the famous Romeo and Juliet can appear, immediately followed by Cominius and Coriolanus. In other words, it doesn't distinguish between characters from different plays.

## Temperature comparison (0.5 vs 1.2)
Temperature 1.2 produced many more grammatical errors, invented words and mixed patterns. It could mix singular and plural, or use verbs that didn't work in the sentence ("he'll worth you a birds?"). It still mixes characters from different plays, with much less logic within the scenes, almost as if the interacting characters were talking about different topics with no connection between them.
Broadly speaking, I'd say the difference was simply in how often the problems appeared and how severe they were. At 1.2, much more grotesque errors appeared, and many times over, while at 0.5 they were fewer and more subtle.

## What I learned
At the level of how LLMs work, I already had the theoretical notion of how they are trained, how they work, tokenization, text generation, etc. But this is the first time I actually had to run everything on hardware and use a dataset to really see how it learns and then how it executes that. I was also struck by the fact that nanoGPT doesn't save the model with the lowest train loss, but the one with the lowest val loss. I had to look into this, and the reason is that val loss measures how well the model generalizes to new text, which is what actually matters. In this experiment we saw that the lowest train loss was 0.62, at step 5000, but by then the model was overfit, with a val loss of 1.70. The best model was the one from step 1750, which had a higher train loss but a lower val loss. So this is what I take away: keep the model at the point where it stops generalizing better, even if training itself continues.

## Open questions
Some of my remaining questions are more philosophical and others are technical.
On the technical side, I'm left wondering how a model's grammar and logic improve, especially in terms of scale, as the model gets even larger. I assume a 10M-parameter model (this one) is not the same as a 10B one. How it tokenizes, how it "breaks down" words, must also play a role.
Another technical question is how it understands context. I pointed out that it mixes characters across plays: how do you make it know which character belongs to which play, and not mix stories? My understanding is that with more memory and more characters it can also hold more context.
I'd like to dig deeper into these technical questions.
The more philosophical question is: Romeo and Juliet is a love story. How does the model understand that it's a "love story"? I understand the logic that, by reading billions of prototypical sentences, it can categorize them into what could be called "a story of type...". But how do you explain to it that this is love? Which would even lead us to ask how a human understands and interprets love. How does a baby, a child or an adult understand what love is?

- How much do coherence and grammar improve with more parameters, more data and better tokenization?
- Does it mix characters because of a short context? Would it improve with a longer context? Or would it need to be taught the boundaries of each play?
- How can abstract concepts like love be represented if they are never defined?
