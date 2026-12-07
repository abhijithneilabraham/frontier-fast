# LFM2.5 MLX patch series

Patch 0001 reuses the byte-level BPE lookup table across requests with the same tokenizer. Each request still gets a new detokenizer. The model weights, generation settings, and MLX kernels use the stock configuration.

This reproduces the tokenizer hunk from [the public request-overhead patch](https://github.com/metaspartan/frontier-fast/commit/8d0698a82a6c8aa4316cdfec5975cab150db2752).

## Exact speculative verification

The draft is a prompt lookup. It normally proposes up to three tokens. The stock LFM2.5 layers verify the draft and project across the full vocabulary. Each response includes the normal vocabulary-sized log-probability vector. The generator keeps the usual path for caller-owned prompt caches and explicit sampling settings.

Apple M1 and M2 use a 6-bit Metal projection that shares the loaded weights across the verification rows. Newer Apple GPUs use MLX's native wide matrix-vector kernel. The local M1 kernel matched the native full logits in the isolated 1-, 2-, and 4-row tests. The four-row head took 13.28 ms instead of 16.24 ms. The full-model experiment matched stock token IDs on four short prompts and matched stock perplexity on the public corpus.

The partial-commit method follows the [public LFM2.5 n-gram implementation](https://github.com/metaspartan/frontier-fast/commit/3a0b7e56f7fecd82b82a74d51c62daac6f78c393). The 6-bit kernel follows MLX's affine matvec arithmetic.

## Longer verified continuations

After the model accepts two complete drafts of at least three tokens each, the proposer checks the last twelve tokens against the current request history. A match lets it propose up to fifteen tokens. The model verifies every proposed token over the full vocabulary. A partial match or a missing draft resets the streak. The request token budget caps the final draft.
