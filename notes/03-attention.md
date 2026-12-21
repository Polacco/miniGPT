# Experiment 03 - Visualizing attention by layer

The goal was to see where each attention head of the experiment 01 model "looks", and to compare an early layer (0) with the last one (5).

## Method
- Input text: `"ROMEO:\nO Juliet, I lov"` (22 characters, positions 0 to 21).
- I computed attention by hand (PyTorch's flash version doesn't expose the weights): embeddings → previous layers → LayerNorm → Q and K → `q @ k.T / sqrt(64)` → causal mask → softmax.
- For the last character (`v`, pos 21), I listed the 5 characters each of the 6 heads attends to the most.

Reference positions: `R`=0, `O`=1, `M`=2, `E`=3, `O`=4, `:`=5, `\n`=6, `J`=9, `,`=15, `l`=19, `o`=20, `v`=21.

## Results — Layer 0

head 0: o (pos 20) 0.65, v (21) 0.24, : (5) 0.03, O (4) 0.02, , (15) 0.02
head 1: o (pos 20) 1.00
head 2: o (pos 20) 0.99
head 3: l (pos 19) 0.90, ' ' (18) 0.04, o (20) 0.02
head 4: l (pos 19) 0.47, o (20) 0.20, J (9) 0.05, v (21) 0.05, M (2) 0.03
head 5: l (pos 19) 0.77, o (20) 0.05, ' ' (18) 0.04, J (9) 0.02


## Results — Layer 5

head 0: R (pos 0) 0.31, : (5) 0.15, O (4) 0.14, M (2) 0.10, \n (6) 0.06
head 1: O (pos 4) 0.18, i (12) 0.10, O (1) 0.10, ' ' (8) 0.09, ' ' (18) 0.07
head 2: O (pos 1) 0.17, R (0) 0.12, , (15) 0.11, O (7) 0.11, o (20) 0.09
head 3: M (pos 2) 0.24, R (0) 0.23, O (1) 0.09, O (4) 0.08, J (9) 0.06
head 4: O (pos 1) 0.13, E (3) 0.12, O (4) 0.09, \n (6) 0.07, R (0) 0.07
head 5: v (pos 21) 0.25, ' ' (8) 0.19, , (15) 0.16, ' ' (18) 0.14, ' ' (16) 0.09


## Comparison
| | Layer 0 | Layer 5 |
|---|---|---|
| Distance | 1–2 characters back | all the way to the start of the text |
| Concentration | highly concentrated (0.9–1.0) | spread out (0.1–0.3) |
| What it looks at | neighboring letters (`l`, `o`) | structure: character name, spaces, commas |

## Observations
- **Layer 0:** heads specialized in fixed distances. Heads 1 and 2 look at the previous character; heads 3 and 5, two back. Together they build the local context "lov", which is enough to predict an `e`.
- **Layer 5:** heads 0, 3 and 4 look at `ROMEO:` (who is speaking); head 5 looks at spaces and commas (word and phrase boundaries).
- General pattern: early layers handle the local, deep layers handle the global.

## Caveats
- In layer 5, the vector at each position already mixes information from everything before it: "the R at pos 0" is no longer just an R.
- Attending heavily to position 0 may be an *attention sink* (heads use it as a discard slot), not necessarily "remembering the character".
- Attention shows where each head pulls information from, not what it does with it (that happens in the MLP).

## Conclusion
I find it interesting to analyze this from my psychology background and to connect it with what we covered in Cognitive Psychology and Neuroscience classes. The brain can be seen as a machine capable of carrying out the various activities and tasks assigned to it; these tasks place demands on executive cognitive functions such as memory, language, inhibition and flexibility. Attention has been shown to be the defining factor in how those tasks are carried out. In other words, the same activity performed by the same person at different times of day (and therefore with different levels of attention) will yield very different performance.
I find it particularly interesting to observe how a mechanism inspired by attention shapes the execution of a task, both in a brain and in an artificial neural network. In both cases, attention works as a filter that decides which information from the environment (or from the context, in this case) is prioritized and which is left aside, and performance depends on that selection. This is clearly visible in the model: early layers attend to the immediate (neighboring letters), while deep layers attend to the global structure (who is speaking, where a sentence ends), which reminds me of the hierarchical processing described in human perception, from local to global.
However, I believe the analogy has its limits. In humans, attention is a limited resource that fluctuates with fatigue, motivation or the time of day, as in the example above. In the model, by contrast, it is a fixed computation: given the same text, the attention is always exactly the same.
