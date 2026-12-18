\# CSC 2560 Final Project — Part 2: Mission Log

\*\*Dataset:\*\* Tiny Shakespeare  
\*\*Model:\*\* GPT-style decoder-only Transformer (from scratch)

\---

\#\# Mission 01 · Find the Signal  
\*\*Lesson:\*\* \[https\://lerabyte.github.io/llm-from-scratch/lessons/01-data.html\](https\://lerabyte.github.io/llm-from-scratch/lessons/01-data.html)

\#\#\# Checkpoint Evidence  
\<\!-- Paste your output or embed a screenshot showing: Mission 1 passed. \--\>  
\['First Citizen:\\nBefore we proceed any further, hear me speak.\\n\\nAll:\\nSpeak, speak.\\n\\nFirst Citizen:\\nYou are all resolved ra'  
" flattering truth of sleep,\\nMy dreams presage some joyful news at hand:\\nMy bosom's lord sits lightly in his throne;\\nAnd "  
'?\\n\\nGREMIO:\\nGood morrow, neighbour Baptista.\\n\\nBAPTISTA:\\nGood morrow, neighbour Gremio.\\nGod save you, gentlemen\!\\n\\nPETRUCHI'\]

\#\#\# Experiment  
\* \*\*What I changed/ran:\*\* Printed three 120-character samples from positions 0.0, 0.5, and 0.9 in the text.  
\* \*\*Sample outputs:\*\*  
  \*'First Citizen:\\nBefore we proceed any further, hear me speak.\\n\\nAll:\\nSpeak, speak.\\n\\nFirst Citizen:\\nYou are all resolved ra'  
" flattering truth of sleep,\\nMy dreams presage some joyful news at hand:\\nMy bosom's lord sits lightly in his throne;\\nAnd "  
'?\\n\\nGREMIO:\\nGood morrow, neighbour Baptista.\\n\\nBAPTISTA:\\nGood morrow, neighbour Gremio.\\nGod save you, gentlemen\!\\n\\nPETRUCHI'

\*\*What I expected:\*\*  
 I expected to see Shakespearean play dialogue formatted in a mostly consistent script style across the beginning, middle, and end of the file.  
\- \*\*What actually happened / Formatting patterns observed (speaker names, line breaks, punctuation, capitalization, repeated words):\*\*  
  \- \*\*Speaker names & capitalization:\*\* Each turn starts with a speaker label followed by a colon and newline (e.g., \`First Citizen:\\n\`, \`All:\\n\`, \`GREMIO:\\n\`, \`BAPTISTA:\\n\`). Interestingly, the capitalization style is not consistent across the whole dataset—earlier sections use Title Case (\`First Citizen\`, \`All\`), while the later section uses ALL CAPS (\`GREMIO\`, \`BAPTISTA\`).  
  \- \*\*Line breaks:\*\* Single newlines (\`\\n\`) separate a speaker label from their dialogue or split lines of speech, while double newlines (\`\\n\\n\`) mark the gap between one speaker finishing and the next speaker starting.  
  \- \*\*Punctuation:\*\* Standard play punctuation appears throughout—colons after speaker names, commas, periods, and question marks (\`?\`).  
  \- \*\*Repeated words:\*\* The 0.9 slice shows repetition 

\- \*\*Interpretation:\*\* 

Because a character-level language model learns directly from raw text patterns, it will pick up both the play's structural rules and its inconsistencies (Title Case vs. ALL CAPS speaker labels). 

![Mission 01 Checkpoint](Mission%201%20a.png)
![Mission 01 Experiment](Mission%201%20b.png)

\#\#\# Comprehension Questions  
1\. \*\*What is the model's training objective?\*\*  
   The model's objective is next-character (next-token) prediction: given a sequence of preceding characters, it predicts a probability distribution for the very next character and adjusts its weights to minimize the error between its prediction and the actual next character in the text.  
2\. \*\*Which split changes the weights?\*\*  
   Only the training split (\`train\_text\`) is used to compute gradients and update the model's weights. The validation split (\`val\_text\`) is only used to evaluate performance.  
3\. \*\*Why keep validation separate?\*\*  
   Keeping a validation split separate lets you check whether the model is actually learning generalizable language patterns rather than just memorizing the training text (overfitting).  
   

\---

## Mission 02 · Invent an Alphabet
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/02-tokenizer.html

### Checkpoint Evidence
'me comfort. What, Camillo there?\n\nCAMILL'
'e comfort. What, Camillo there?\n\nCAMILLO'
Mission 2 passed.

### Experiment
* **What I changed:** Changed BLOCK_SIZE from 8 to 64 and decoded a row from one batch for each.
* **Outputs:**
  * BLOCK_SIZE = 8 (vocab_size = 65): ' thou be'
  * BLOCK_SIZE = 64 (vocab_size = 65): 'rant down,\nYou sleep in peace, the tyrant being slain;\nIf you do'
* **What I expected:** I expected the `BLOCK_SIZE = 8` row to be much shorter and harder to read out of context, while `BLOCK_SIZE = 64` would show more complete phrasing, and that `vocab_size` would stay the same for both.
* **What actually happened:** With `BLOCK_SIZE = 8`, the model only sees a tiny fragment (`' thou be'`). With `BLOCK_SIZE = 64`, it sees a much richer chunk spanning multiple lines, punctuation, and meaning (`'rant down,\nYou sleep in peace, the tyrant being slain;\nIf you do'`). In both runs, `vocab_size` remained `65`.
* **Interpretation (context length vs. vocabulary size):** `BLOCK_SIZE` controls the model's context window—how many characters it can look at in a single sequence—without changing the alphabet (`vocab_size`) used to encode those characters.

![Mission 02 Checkpoint](Mission%202%20a.png)
![Mission 02 Experiment](Mission%202%20b.png)

### Comprehension Questions
1. **Why do we use character tokens instead of words or subwords in this project?**
   Character tokens keep the tokenizer very simple and the vocabulary tiny (65 unique characters for Tiny Shakespeare), which makes it easy to inspect, debug, and learn how language models work from scratch without complex preprocessing.
2. **What does it mean if encode → decode changes the phrase?**
   It means the tokenizer is lossy or broken—some character wasn't in the vocabulary or the character-to-ID (`stoi`) and ID-to-character (`itos`) mappings aren't exact inverses of each other.
3. **What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
   `BLOCK_SIZE` controls the maximum context length (number of consecutive tokens/characters per sequence the model sees at once). `BATCH_SIZE` controls how many independent sequences are processed in parallel during a single training step. 
   

\---

## Mission 03 · Make It Speak Badly
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/03-bigram.html

### Checkpoint Evidence
Loss dropped steadily during 1,000 steps of training:
- Step 0: loss = 4.7220
- Step 200: loss = 2.9326
- Step 400: loss = 2.5531
- Step 600: loss = 2.5294
- Step 800: loss = 2.4875
- Step 999: loss = 2.4567

Before training produced pure random characters (e.g., `pYCXxfRkRZd...`), while after training it produced plausible spacing, punctuation, line breaks, and short English-like fragments (`and`, `me`, `MP:`).

### Experiment
* **What I changed:** Trained one bigram model for 20 steps and another for 500 steps using the same prompt (`\n`) and random seed (`1337`).
* **Outputs:**
  * 20 steps (final loss: 4.4465): `"\npYCXxfRkRZd\nwc'wfNfT;OlLTEeC K\njxqPToTb?bXAUG:C-SGJO-33SM:C?YI3a\nnhs:LVXJFhXeNuwqhOM$G.tSVr dXlaSZaNevjw3cHPyZWk,f'qZa-oizCjmuX\nnYoR&$FMVTfXibIcB!"`
  * 500 steps (final loss: 2.5651): `"\n\n\ncExfikRO:\nTI'wi,SThis s, btKEY: set bobeAUS:CaS:gO:3 my d?\nLUCous:\nWanthar u qur, vet?\nF dXENDoate awice my.\nWhastacomzoroup\nYow&$FMETf is"`
* **What I expected:** I expected 20 steps to still look almost completely random with a high loss, and 500 steps to drop the loss significantly and start picking up real word spacing and common English letter combinations.
* **What actually happened (specifics on spelling, spacing, punctuation, and letter combinations):**
  * **Loss:** Dropped from `4.4465` at 20 steps to `2.5651` at 500 steps.
  * **Spelling & letter combinations:** At 20 steps, characters are random mixtures of upper/lowercase letters, digits, and symbols (`pYCXxfRkRZd`, `SGJO-33SM`, `oizCjmuX`). At 500 steps, recognizable short words and English bigrams appear (`This`, `set`, `my`, `is`, `vet`, `th`, `an`, `er`).
  * **Spacing:** At 20 steps, spaces are rare and create long unbroken strings. At 500 steps, words are separated by regular spaces much more closely matching real text.
  * **Punctuation & structure:** At 20 steps, punctuation is scattered randomly (`;`, `?`, `-`, `$`, `&`). At 500 steps, colons and newlines begin mimicking Shakespearean speaker-label formatting (`cExfikRO:\n`, `LUCous:\n`), though rare symbols like `$` and `3` still occasionally leak in.
* **Interpretation:** Even though a bigram model can only look at the single previous character, 500 steps of training is enough for it to learn basic character transition frequencies—like which letters commonly follow one another, when spaces occur, and that colons are often followed by newlines.

![Mission 03 Checkpoint](Mission%203%20a.png)
![Mission 03 Experiment](Mission%203%20b.png)

### Comprehension Questions
1. **Why build a bigram model first when we know it will be bad?**
   It serves as a simple, working baseline that verifies the entire training, loss, and text-generation pipeline end-to-end before adding complexity. It also gives you a clear performance benchmark to prove later improvements (like embeddings and attention) actually help.
2. **What are logits?**
   Logits are the raw, unnormalized score predictions output by the model for every character in the vocabulary at each position. Passing logits through softmax converts them into a probability distribution that sums to 1.
3. **What are the five important actions in the training loop?**
   1. Fetch a batch of input/target data 
   2. Run the forward pass to compute predictions and loss.
   3. Clear old gradients .
   4. Run backpropagation to compute new gradients .
   5. Update the model's weights.
   

\---

## Mission 04 · Give It a Memory
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/04-context.html

### Checkpoint Evidence
token IDs:       torch.Size([32, 64])
token vectors:   torch.Size([32, 64, 32])
context vectors: torch.Size([32, 64, 32])
logits:          torch.Size([32, 64, 65])

### Experiment
* **What I changed:** Replaced the causal (lower-triangular) average matrix with an identity matrix to remove communication between positions, then compared both loss and generated text after 600 training steps.
* **Comparison (loss & generation):**
  * Causal average (final loss: 3.1277): `'\nCAUELSRRR0:\n0c0wE,ST OL T,e\ntK\nna:iPeo MBbeAu etaSth0ta SM:dalaha\nnhs:ar hthheuuwqhrt vetb r dtlahoaoe awccr   aeefnsdaeuy'`
  * Identity matrix (final loss: 2.4871): `'\n\n\ncExthantridcowilen is by bth\n\nHAPet bube d eravegrth my calatanss:\nWanthar usqurthe.\nWar dilasoate awice my.\n\nOnstacom'`
* **What I expected:** I expected the causal average to beat the identity matrix because it can see previous characters instead of only the current character.
* **What actually happened:** The identity matrix achieved a noticeably lower loss (`2.4871` vs. `3.1277`) and produced cleaner, more bigram-like words and punctuation (`is`, `by`, `my`, speaker labels with colons). The causal average produced much messier output with odd capitalization and digits/symbols.
* **Interpretation:** A uniform, unweighted causal average treats every earlier character equally, which washes out the signal from the most recent character (the strongest immediate cue for predicting the next character). This proves that simply giving a model "memory" isn't enough—it needs *selective, learned* weighting (self-attention), which is what Mission 05 introduces.

![Mission 04 Checkpoint](Mission%204%20a.png)
![Mission 04 Experiment](Mission%204%20b.png)

### Comprehension Questions
1. **Why is a token ID not enough? Why do we need embeddings?**
   A token ID is just an arbitrary label (like index 42 vs. index 43), so its numerical value doesn't carry any meaning or similarity between characters. Embeddings map each ID to a dense vector of learnable numbers where the model can encode useful features and relationships.
2. **Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
   Without positional embeddings, the model treats a sequence like an unordered bag of tokens—it can't tell which character came first, second, or last. Adding position embeddings lets the model distinguish word and character order.
3. **What does the lower-triangular matrix enforce?**
   It enforces **causality** each position can only look at itself and earlier positions, never peeking ahead at future tokens it's supposed to be predicting.
   

\---

## Mission 05 · Teach It What Matters
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/05-attention.html

### Checkpoint Evidence
The masked causal self-attention map is strictly lower-triangular. The entire upper-right triangle is black (zero attention weight), confirming that each position only attends to itself and earlier positions, while position 0 attends 100% (1.0) to itself.
![Causal Attention Map Masked](path/to/mission05_masked.png)

### Experiment
* **What I changed:** Temporarily removed the causal mask (`use_mask=False`) and plotted the resulting attention map on the same input slice.
* **Observation / Screenshot:** With the mask removed, the entire 16x16 grid lights up with non-zero weights, including the upper-right triangle. The colorbar scale also shifts down from 1.0 to 0.40 because each row's attention probability is now spread across all 16 positions instead of only past positions.
![Unmasked Attention Map](path/to/mission05_unmasked.png)
* **What I expected:** I expected the upper-right triangle to fill in with non-zero weights instead of staying black, allowing early positions to see later positions.
* **What actually happened:** Every position, including position 0, attended to future positions across the full sequence. The code ran cleanly without any shape errors or crashes.
* **Interpretation (why low loss alone doesn't prove a setup is valid):** Without a causal mask, a language model can cheat during training by peeking at future tokens that contain the answer it is supposed to predict. It would achieve an artificially low training loss without learning how to actually predict the next token. That is why inspecting the attention map and verifying the masking logic matters just as much as watching the loss drop.

![Mission 05 Checkpoint](Mission%205%20a.png)
![Mission 05 Experiment](Mission%205%20b.png)

### Comprehension Questions
1. **What are query, key, and value in one sentence each?**
   * **Query:** The query vector represents what the current token is looking for in the sequence.
   * **Key:** The key vector represents what information each token has to offer so it can be matched against queries.
   * **Value:** The value vector carries the actual information that gets passed forward and summed together based on the attention weights.
2. **Why do we scale the dot products by head_size ** -0.5?**
   Scaling keeps the dot-product scores from growing too large as `head_size` increases, which prevents softmax from saturating into extreme one-hot peaks where gradients become tiny and hard to train.
3. **Why must the mask be applied before softmax?**
   Setting future positions to negative infinity before softmax ensures their exponentiated values become exact zeros, so the remaining valid past positions still properly normalize and sum to 1.
   

\---

## Mission 06 · Assemble the Transformer
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/06-transformer.html

### Checkpoint Evidence
Logits shape: torch.Size([2048, 65])
Loss: 4.34304141998291
Parameters: 816,705

### Experiment
* **What I changed:** Instantiated the `GPTLanguageModel` with `num_layers` set to 1, 2, and 4 (without training) and printed both total parameter counts and Transformer block parameter counts for each depth.
* **Outputs:**
  * num_layers = 1 | Total params: 223,041 | Transformer blocks params: 197,888
  * num_layers = 2 | Total params: 420,929 | Transformer blocks params: 395,776
  * num_layers = 4 | Total params: 816,705 | Transformer blocks params: 791,552
* **What I expected:** I expected the total parameter count to increase linearly with each added layer, while the embedding and output layers stayed the same size.
* **What actually happened:** Every single Transformer block adds exactly 197,888 parameters. Going from 1 to 2 layers doubled the block parameters (197,888 to 395,776), and going from 2 to 4 layers doubled them again (395,776 to 791,552). The remaining parts of the model stayed completely fixed at 25,153 parameters regardless of depth (`223,041 - 197,888 = 25,153`).
* **Interpretation (which parts grow and which model trains slowest):** The parts that grow with depth are the stacked Transformer blocks, specifically the multi-head self-attention projections (query, key, value, and output projection), the feed-forward network layers, and the two LayerNorm layers inside each block. The token embeddings, positional embeddings, final LayerNorm, and `lm_head` do not change with depth. The 4-layer model will train the slowest because it has nearly four times as many parameters as the 1-layer model and must pass data sequentially through all four blocks during both the forward pass and backpropagation, requiring more matrix multiplications and gradient updates per step.

![Mission 06 Checkpoint](Mission%206%20a.png)
![Mission 06 Experiment](Mission%206%20b.png)

### Comprehension Questions
1. **Why use multiple attention heads instead of one big head?**
   Multiple heads let the model attend to different types of relationships at the same time in parallel. For example, one head might focus on spelling and adjacent letters, another on punctuation or line breaks, and another on speaker names earlier in the context.
2. **What do residual connections (`x + sublayer(x)`) help with?**
   Residual connections create a direct highway for gradients to flow backward through deep networks during training, preventing vanishing gradients and making it much easier to optimize stacked layers. They also let each block learn a small refinement to the existing representation rather than rewriting it from scratch.
3. **What is the role of the feed-forward network after attention?**
   While self-attention lets tokens gather information from other tokens in the sequence, the feed-forward network processes each token's combined information independently. It adds nonlinear computation capacity so the model can think about and transform what it gathered before passing it to the next layer.
   

\---

## Mission 07 · Train and Evaluate Your Model
**Lesson:** https://lerabyte.github.io/llm-from-scratch/lessons/07-training.html

### Checkpoint Evidence
Trained the 4-layer `GPTLanguageModel` for 2,500 steps on a T4 GPU:
- Step    0 | train loss: 4.3354 | val loss: 4.3353
- Step  500 | train loss: 2.2968 | val loss: 2.3103
- Step 1000 | train loss: 2.0689 | val loss: 2.1000
- Step 1500 | train loss: 1.9156 | val loss: 1.9939
- Step 2000 | train loss: 1.8196 | val loss: 1.9299
- Step 2499 | train loss: 1.7589 | val loss: 1.8914

After training, the model generated Shakespeare-style dialogue complete with speaker names (`SANUS:`, `POLONCESTES:`), line breaks, punctuation, and readable English words.

### Experiment
* **What I changed:** Generated 180 new tokens from the same trained model, prompt (`\nKING:`), and random seed (`1337`) using three different temperature values: `0.4`, `0.8`, and `1.2` (with `top_k=20`).
* **Outputs:**
  * Temperature 0.4:
    `KING:`
    `I may for you with the so be made the way to the grace`
    `Merving of the be the with his be the the the with more,`
    `That with must of the coust he contile did thee mine`
    `The hand the s`
  * Temperature 0.8:
    `KING:`
    `You beford, come, which you that see bout to take`
    `Ond my callears barthipher wick he to cheept`
    `Hate away, my thanst to morrow`
    `You shatefuld heart mile did that mire, sent, not tim`
  * Temperature 1.2:
    `KING:`
    `You befordidlewing, is now this: you boay do:`
    `Whach-a my calied`
    `he art that nother to bardeshallate away, my.`
    `HENRY YORKEN RIY:`
    `Go, to firth but mil; dill, at mire, sengmin;`
    `Stis`
* **What I expected:** I expected the lowest temperature (`0.4`) to be the safest and most repetitive, `0.8` to be a good balance between coherence and variety, and `1.2` to be the most unpredictable with more spelling errors.
* **What actually happened:** At temperature `0.4`, the model strongly favored very common words and got stuck repeating `"the"` and `"with"` (`"of the be the with his be the the the with more"`), even though most individual words were spelled cleanly. At temperature `0.8`, the text had much better variety and flow with realistic punctuation and fewer repetitive loops, though some made-up words appeared (`"beford"`, `"callears"`). At temperature `1.2`, the output became the most chaotic, with long invented words (`"befordidlewing"`, `"bardeshallate"`), unusual punctuation (`;`, `-`, `:`), and a sudden switch to a new speaker label (`HENRY YORKEN RIY:`).
* **Interpretation:** Temperature rescales the logits before softmax. A lower temperature sharpens the probability distribution so the model repeatedly picks the single safest next character, leading to dull or looping text. A higher temperature flattens the distribution so rarer characters get chosen more often, increasing variety and creativity at the cost of spelling accuracy and coherence.

![Mission 07 Checkpoint](Mission%207%20a.png)
![Mission 07 Experiment](Mission%207%20b.png)

### Comprehension Questions
1. **Why do we track both train loss and val loss during training?**
   Tracking both lets us verify that the model is actually learning general patterns rather than just memorizing the training data. When train loss keeps dropping while val loss flattens out or starts rising, that gap is a sign of overfitting.
2. **What does `model.eval()` and `torch.no_grad()` do?**
   `model.eval()` switches layers like Dropout into evaluation mode so they behave deterministically without randomly dropping neurons during testing or generation. `torch.no_grad()` tells PyTorch not to track gradients during the forward pass, which saves GPU memory and speeds up evaluation and generation.
3. **What is the difference between temperature and top-k sampling?**
   Temperature rescales all logits before softmax to make the probability distribution either sharper (more predictable) or flatter (more random). Top-k sampling completely cuts off the long tail of unlikely tokens by keeping only the `k` highest-scoring candidates and setting all other logits to negative infinity before sampling.
