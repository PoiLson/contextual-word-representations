# The Same Word, Different Meaning: Static vs. Contextual Word Representations

# Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PoiLson/contextual-word-representations/blob/main/dnn_project.ipynb)

## **Authors**  

Group Project of: 

- **Moulkioti Sotiria** — [GitHub](https://github.com/Sotiria-Moulkioti)
- **Mylonaki Danai** — [GitHub](https://github.com/PoiLson)

for the lesson of Deep Neural Networks in DSIT.

## Main idea

**Can AI understand how the meaning of a word changes depending on its context?**

The idea for this project was inspired by this [post](https://blog.dailydoseofds.com/p/the-limitation-of-static-embeddings).

As the post explains, the same English word can have several meanings depending on its surroundings.
Our goal is to investigate whether models can distinguish the surrounding sentence in order to identify the intended meaning.

For example:

`Target word: bank`
> "She went to the *bank* to withdraw money."
> 
> "They sat on the *bank* of the river."

`Target word: bright`
> "The room was *bright*".
> 
> "She is a *bright* student".

```Note: The examples above are illustrative and are not taken directly from the WiC dataset```

Traditional embeddings such as Word2Vec assign each word type a *single* vector representation, regardless of its context.
On the contrary, contextual models such as BERT generate representations that depend on the surrounding tokens/words.

And this raises our research question...

## Research Question

Our main research question is:

**To what extent do contextual neural representations outperform static word embeddings in identifying whether
a word has the same meaning across different sentences?**

Our primary objective is to investigate word meaning in context, rather than sentence classification or text generation.

## Dataset

We use the [Word-in-Context (WiC) dataset](https://pilehvar.github.io/wic/), a benchmark for evaluating whether a word expresses the same meaning in different contexts.

Each example consists of two English sentences containing the same target word, together with a binary label indicating whether its meaning is preserved across the two contexts:

- **T (True):** The target word has the same meaning in both sentences.
- **F (False):** The target word has different meanings in the two sentences.

For example, consider the target word **bank**:

**Same meaning (T):**
> She deposited money in the **bank**.
>
> The **bank** approved her loan.

**Different meaning (F):**
> She deposited money in the **bank**.
>
> They were sitting on the river **bank**.

*Note: These examples are illustrative and are not taken directly from the WiC dataset.*

### Dataset Structure

The dataset is organized into three splits:

- `train/` — Used for training models and selecting classification parameters.
- `dev/` — Used for validation, preliminary evaluation, and model selection.
- `test/` — Reserved for final evaluation.

Each split contains two text files:

- `{split}.data.txt` — Contains the target word, part of speech, target-word positions, and both sentences.
- `{split}.gold.txt` — Contains the corresponding ground-truth labels (T or F).

The data and gold files are aligned line by line, meaning that each label corresponds to the example on the same line in the data file.

## Data Processing and Exploratory Data Analysis

We load and preprocess the WiC dataset, verify data integrity, and explore characteristics relevant to the classification task.

The dataset contains **7,466 sentence pairs**, distributed as follows:

| Split | Purpose | Pairs | T | F | Class Balance |
|---|---|---:|---:|---:|---|
| `train` | Training | 5,428 | 2,714 | 2,714 | 50% / 50% |
| `dev` | Validation | 638 | 319 | 319 | 50% / 50% |
| `test` | Final evaluation | 1,400 | 700 | 700 | 50% / 50% |

Our exploratory analysis examines sentence lengths, part-of-speech distributions, target-word positions, vocabulary overlap, and dataset integrity.

All 7,466 examples passed the implemented integrity checks, and no identical input pairs were found across dataset splits.

## Proposed Methodology

We plan to investigate several approaches, starting with simpler models and progressively introducing more advanced neural
architectures.

1. **Static Word Embeddings**

   We will first investigate traditional word embeddings, such as **Word2Vec** or **GloVe**.

   These methods represent each word using a fixed vector, irrespective of where it appears. We plan to use these representations
   to establish a baseline performance, including a context-based classifier that uses surrounding words.

2. **Recurrent Neural Networks**

   We will then investigate a **Bidirectional Long Short-Term Memory (BiLSTM)** network.

   Unlike static word representations alone, a BiLSTM processes the surrounding sequence and generates context-dependent hidden
   representations. We aim to examine whether these representations can help identify differences in word meaning across sentences

3. **Contextual Word Embeddings**

   Finally, we will investigate contextual representations obtained from a pretrained **BERT** model.

   BERT uses the Transformer architecture and self-attention mechanisms to generate representations that depend on the context of
   each word. We plan to compare its representations with those obtained from the previous approaches. Depending on the available
   time and computational resources, we may also investigate the effect of fine-tuning BERT on the selected task.

## Experimental Evaluation

We plan to evaluate the proposed approaches using the classification labels provided by the WiC dataset.

For quantitative evaluation, we plan to use:
- **Accuracy**: The proportion of correctly classified sentence pairs.
- **Precision and Recall**: To investigate the performance of the models on each class.
- **F1-score**: To summarize the balance between precision and recall.

We also intend to investigate how different representation methods affect classification performance. Additionally, we may
explore the learned embedding spaces through visualization techniques to better understand how context influences word representations.
