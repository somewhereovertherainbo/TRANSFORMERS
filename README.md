# Transformers, from scratch and with Hugging Face

Three notebooks that go from building attention by hand to using pretrained models.

## TRANSFORMERS_SCRATCH.ipynb

- Self-attention and multi-head attention, first with loops, then vectorised.
- Transformer blocks, sinusoidal positional encoding, an encoder for classification, and a decoder with causal masking plus a greedy text generator.
- The encoder, trained from scratch on SST-2 (binary sentiment), reaches 94.5% train and 79.1% validation accuracy. The gap is the overfitting you expect from a small model with no pretraining.

## FINE_TUNING_SENTIMENT_ANALYSIS.ipynb

- How tokenizers work: special tokens, padding, truncation.
- Fine-tunes DistilBERT on SST-2 with the Hugging Face Trainer, saves the model and serves it through a pipeline.

## USING_TRANSFORMERS.ipynb

- Pretrained pipelines for sentiment, text generation, masked language modelling, named entity recognition, summarisation, translation, question answering and zero-shot classification.
- Sentiment on airline tweets (positive vs negative) with the default DistilBERT SST-2 model: 0.89 accuracy, 0.76 F1, 0.95 ROC AUC. The classes are imbalanced, which is why F1 is lower than accuracy.

## Run it

Open any notebook in Colab with its badge. A GPU runtime helps for training.
