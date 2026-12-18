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

### Comprehension Questions
1. **Why do we use character tokens instead of words or subwords in this project?**
   Character tokens keep the tokenizer very simple and the vocabulary tiny (65 unique characters for Tiny Shakespeare), which makes it easy to inspect, debug, and learn how language models work from scratch without complex preprocessing.
2. **What does it mean if encode → decode changes the phrase?**
   It means the tokenizer is lossy or broken—some character wasn't in the vocabulary or the character-to-ID (`stoi`) and ID-to-character (`itos`) mappings aren't exact inverses of each other.
3. **What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
   `BLOCK_SIZE` controls the maximum context length (number of consecutive tokens/characters per sequence the model sees at once). `BATCH_SIZE` controls how many independent sequences are processed in parallel during a single training step. 
   

\---

\#\# Mission 03 · Make It Speak Badly  
\*\*Lesson:\*\* \[https\://lerabyte.github.io/llm-from-scratch/lessons/03-bigram.html\](https\://lerabyte.github.io/llm-from-scratch/lessons/03-bigram.html)

\#\#\# Checkpoint Evidence  
\<\!-- Paste before/after generation output \+ evidence of falling loss \--\>  
\[Paste checkpoint output here\]

\#\#\# Experiment  
\* \*\*What I changed:\*\* Trained one bigram model for 20 steps and another for 500 steps using the same prompt and random seed.  
\* \*\*Outputs:\*\*  
  \* 20 steps: \[Paste generated output\]  
  \* 500 steps: \[Paste generated output\]  
\* \*\*What I expected:\*\*   
\* \*\*What actually happened (be specific about spelling, spacing, punctuation, and letter combinations):\*\*   
\* \*\*Interpretation:\*\* 

\#\#\# Comprehension Questions  
1\. \*\*Why build a bigram model first when we know it will be bad?\*\*  
     
2\. \*\*What are logits?\*\*  
     
3\. \*\*What are the five important actions in the training loop?\*\*  
   

\---

\#\# Mission 04 · Give It a Memory  
\*\*Lesson:\*\* \[https\://lerabyte.github.io/llm-from-scratch/lessons/04-context.html\](https\://lerabyte.github.io/llm-from-scratch/lessons/04-context.html)

\#\#\# Checkpoint Evidence  
\<\!-- Paste shape outputs for token IDs, token vectors, context vectors, and logits \--\>  
\[Paste checkpoint output here\]

\#\#\# Experiment  
\* \*\*What I changed:\*\* Replaced the causal (lower-triangular) matrix with an identity matrix to remove communication between positions.  
\* \*\*Comparison (loss & generation):\*\*  
  \* Causal average: \[Loss / output\]  
  \* Identity matrix: \[Loss / output\]  
\* \*\*What I expected:\*\*   
\* \*\*What actually happened:\*\*   
\* \*\*Interpretation:\*\* 

\#\#\# Comprehension Questions  
1\. \*\*Why is a token ID not enough? Why do we need embeddings?\*\*  
     
2\. \*\*Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")\*\*  
     
3\. \*\*What does the lower-triangular matrix enforce?\*\*  
   

\---

\#\# Mission 05 · Teach It What Matters  
\*\*Lesson:\*\* https\://lerabyte.github.io/llm-from-scratch/lessons/05-attention.html

\#\#\# Checkpoint Evidence  
\<\!-- Embed a screenshot of your lower-triangular attention map \--\>  
\!\[Attention Map\](path/to/attention\_map.png)

\#\#\# Experiment  
\* \*\*What I changed:\*\* Temporarily removed the causal mask and inspected the resulting attention map.  
\* \*\*Observation / Screenshot:\*\* \<\!-- Describe or embed the unmasked map \--\>  
\* \*\*What I expected:\*\*   
\* \*\*What actually happened:\*\*   
\* \*\*Interpretation (why low loss alone doesn't prove a setup is valid):\*\* 

\#\#\# Comprehension Questions  
1\. \*\*What are query, key, and value in one sentence each?\*\*  
   \* \*\*Query:\*\*   
   \* \*\*Key:\*\*   
   \* \*\*Value:\*\*   
2\. \*\*Why do we scale the dot products by head\_size \*\* \-0.5?\*\*  
     
3\. \*\*Why must the mask be applied before softmax?\*\*  
   

\---

\#\# Mission 06 · Assemble the Transformer  
\*\*Lesson:\*\* \[https\://lerabyte.github.io/llm-from-scratch/lessons/06-transformer.html\](https\://lerabyte.github.io/llm-from-scratch/lessons/06-transformer.html)

\#\#\# Checkpoint Evidence  
\<\!-- Paste logits shape, finite loss value, and parameter count \--\>  
\[Paste checkpoint output here\]

\#\#\# Experiment  
\* \*\*What I changed:\*\* Printed parameter counts for 1, 2, and 4 layers without training.  
\* \*\*Parameter counts:\*\*  
  \* 1 layer: \[count\]  
  \* 2 layers: \[count\]  
  \* 4 layers: \[count\]  
\* \*\*Which parts grow with depth:\*\*   
\* \*\*Prediction (which model trains more slowly and why):\*\* 

\#\#\# Comprehension Questions  
1\. \*\*Why does one attention head need multiple heads (multi-head attention)?\*\*  
     
2\. \*\*What is the role of the feed-forward layer compared to attention?\*\*  
     
3\. \*\*What is the purpose of residual connections?\*\*  
   

\---

\#\# Mission 07 · Bring It to Life  
\*\*Lesson:\*\* \[https\://lerabyte.github.io/llm-from-scratch/lessons/07-training.html\](https\://lerabyte.github.io/llm-from-scratch/lessons/07-training.html)

\#\#\# Checkpoint Evidence  
\* \*\*Train / val losses finite & improving:\*\* \[Paste loss log or screenshot\]  
\* \*\*Generated without exceeding context window:\*\* \[Confirmed / sample output\]  
\* \*\*Low vs. high temperature comparison:\*\*  
  \* Low temperature: \[Paste output\]  
  \* High temperature: \[Paste output\]  
\* \*\*Saved checkpoint file:\*\* \[filename.pt\]

\#\#\# Experiment (Three-Stage Comparison)  
\* \*\*Prompt used:\*\* \[Paste identical prompt\]  
\* \*\*Random Transformer weights:\*\* \[Paste output\]  
\* \*\*Trained bigram model:\*\* \[Paste output\]  
\* \*\*Trained Transformer:\*\* \[Paste output\]  
\* \*\*Analysis (spelling, punctuation, structure, consistency, and repetition):\*\* 

\#\#\# Comprehension Questions  
1\. \*\*What three questions must training answer? (What proves training worked?)\*\*  
     
2\. \*\*What does temperature change, and what does it not change?\*\*  
     
3\. \*\*Why is this a base model, not a chatbot?\*\*
