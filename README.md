This notebook is part of my learning journey through the Hugging Face NLP Course. It focuses on understanding how tokenizers work internally by building different tokenization algorithms from scratch using the Hugging Face tokenizers library.

Instead of simply using pretrained tokenizers, this project explores the individual components involved in designing, training, testing, and integrating custom tokenizers.

Topics Covered

WordPiece Tokenizer: Building and training a WordPiece tokenizer with BERT-style normalization, pre-tokenization, special tokens, and post-processing.

BPE (Byte Pair Encoding): Implementing a byte-level BPE tokenizer, training its vocabulary, and understanding token offsets and decoding.

Unigram Tokenizer: Building a Unigram tokenizer with normalization, Metaspace pre-tokenization, special tokens, and post-processing.

Practical Implementations

Loading the WikiText-2 dataset using Hugging Face Datasets.

Creating a training corpus generator for memory-efficient dataset processing.

Configuring tokenizer models, normalizers, and pre-tokenizers.

Training custom tokenizers with a vocabulary size of 25,000.

Encoding and decoding text.

Working with special tokens such as [UNK], [CLS], [SEP], and [MASK].

Implementing post-processing for single and paired sentences.

Understanding token IDs, type IDs, and character offsets.

Saving and reloading trained tokenizers.

Integrating custom tokenizers with the Hugging Face Transformers library.

