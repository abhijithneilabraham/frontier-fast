# LFM2.5 MLX patch series

Patch 0001 reuses the byte-level BPE lookup table across requests with the same tokenizer. Each request still gets a new detokenizer. The model weights, generation settings, and MLX kernels use the stock configuration.

This reproduces the tokenizer hunk from [the public request-overhead patch](https://github.com/metaspartan/frontier-fast/commit/8d0698a82a6c8aa4316cdfec5975cab150db2752).
