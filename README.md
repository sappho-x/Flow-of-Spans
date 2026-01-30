# Flow of Spans: Generalizing Language Models to Dynamic Span-Vocabulary via GFlowNets

![](pics/arc.png)

The official implementation of the paper:
**Flow of Spans: Generalizing Language Models to Dynamic Span-Vocabulary via GFlowNets** (*Accepted at ICLR 2026*).

## Introduction

We propose **Flow of SpanS (FoSS)**, a principled **GFlowNets** framework for span generation that generalizes language modeling beyond fixed-token vocabularies. Standard autoregressive models generate text token-by-token, inducing a tree-structured state space that limits flexibility and exploration. In contrast, FoSS constructs a dynamic span vocabulary by segmenting retrieved text, ensuring a **Directed Acyclic Graph (DAG) state space**. This structure allows the model to explore diverse compositional paths in state space. By optimizing with GFlowNets objectives and specialized reward models, FoSS significantly enhances generalization capabilities and text generation quality compared to tree-constrained baselines.

## Experimental Results

FoSS achieves consistent improvements across open-ended generation, domain adaptation, and knowledge-intensive tasks.

### Open-Ended Text Generation

FoSS significantly improves generation quality (MAUVE) and diversity compared to strong baselines on WikiText-103.

| Method | In-Domain (MAUVE) | Out-of-Domain (MAUVE) | Scaling Data Store (MAUVE) |
| :--- | :---: | :---: | :---: |
| **Transformer (w/ FT)** | 19.87 | 19.92 | 20.21 |
| **kNN-LM** | 26.85 | 23.31 | 23.39 |
| **RETRO** | 22.86 | 18.70 | 22.87 |
| **CoG** | 26.01 | 21.31 | 24.68 |
| **GFlowNets-FT** | 26.58 | 28.62 | - |
| **FoSS (Ours)** | **31.65** | **32.17** | **33.79** |

### Knowledge-Intensive Tasks

We evaluated FoSS on five QA datasets, using a classification-with-options approach. FoSS consistently outperforms the fine-tuned Transformer and CoG baselines.

| Method | TruthfulQA | OpenBookQA | ARC-Challenge | MedMCQA | Med-USMLE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Transformer (w/ FT)** | 28.76 | 22.71 | 24.00 | 26.95 | 24.15 |
| **CoG** | 29.38 | 24.29 | 24.34 | **27.55** | 25.06 |
| **FoSS (Ours)** | **30.45** | **26.20** | **24.63** | 27.44 | **25.27** |

### Scaling Experiments

We evaluate FoSS by scaling three factors: retrieval memory, training data, and model size. Results show FoSS scales well, delivering consistent performance gains as resources increase.

![](pics/scaling.png)

## Setup

Code will be released soon.

## Citation

If you find this work or code useful, please cite our paper:

```
@inproceedings{
    xue2026flow,
    title={Flow of Spans: Generalizing Language Models to Dynamic Span-Vocabulary via {GF}lowNets},
    author={Bo Xue, Yunchong Song, Fanghao Shao, Xuekai Zhu, Lin Chen, Luoyi Fu, Xinbing Wang, Zhouhan Lin},
    booktitle={The Fourteenth International Conference on Learning Representations},
    year={2026},
    url={https://openreview.net/forum?id=i5Yfc5RY9q}
}
```