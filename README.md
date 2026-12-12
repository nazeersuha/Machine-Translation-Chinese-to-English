# Chinese-to-English Machine Translation

A comparative study of neural machine translation approaches using **LSTM Sequence-to-Sequence with Attention** and a fine-tuned **MarianMT Transformer**.

## Project Overview

This project explores neural machine translation from Chinese to English by implementing and evaluating two deep learning approaches.

The first approach uses a custom LSTM-based Sequence-to-Sequence architecture with an Attention mechanism. The second uses a pretrained MarianMT Transformer model, fine-tuned for the translation task.

The models are evaluated using BLEU and chrF metrics to examine translation quality.

## Models Implemented

### 1. LSTM Seq2Seq with Attention
- Encoder-decoder architecture using LSTM networks.
- Attention mechanism to help the decoder focus on relevant input tokens.
- Trained for 10 epochs.
- Validation loss monitored during training.

### 2. MarianMT Transformer
- Pretrained model: `Helsinki-NLP/opus-mt-zh-en`.
- Fine-tuned for Chinese-to-English translation.
- Transformer-based sequence generation.
- Beam search experiments to investigate decoding performance.

## Dataset

- Language pair: Chinese → English.
- Training samples: 8,000.
- Validation samples: 1,250.
- Test samples: 1,250.

## Evaluation Metrics

- **BLEU:** Measures the overlap of generated translations with reference translations.
- **chrF:** Measures character n-gram similarity between generated and reference translations.

### Recorded Results

| Model / Evaluation | BLEU | chrF |
|---|---:|---:|
| LSTM Seq2Seq with Attention | 0.38 | 7.91 |
| MarianMT – Final evaluation (beam size 6) | 20.54 | 45.93 |

### Beam Search Experiments

Recorded MarianMT beam-search experiment outputs:

| Beam Size | BLEU | chrF |
|---:|---:|---:|
| 1 | 18.88 | 45.07 |
| 4 | 19.40 | 45.71 |
| 6 | 19.57 | 45.83 |

*Note: The beam-search experiment outputs and final evaluation are reported separately as recorded in the notebook.*

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- MarianMT
- SentencePiece
- SacreBLEU
- NumPy
- Pandas
- Matplotlib

## Repository Structure

```text
Machine-Translation-Chinese-to-English/
│
├── CIA3_Machine_Translation.ipynb
├── requirements.txt
└── README.md
```

## Key Learning Outcomes

- Understanding encoder-decoder architectures for neural machine translation.
- Implementing an Attention mechanism in an LSTM-based model.
- Fine-tuning a pretrained Transformer model.
- Evaluating translation quality using BLEU and chrF.
- Exploring beam search for sequence generation.
- Comparing recurrent and Transformer-based translation approaches.

## How to Run

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook using Jupyter Notebook or Google Colab.
4. Execute the cells in sequence.

## Project Context

Developed as part of the CIA 3 NLP Mini Project – M.Sc. Artificial Intelligence and Cybersecurity.

