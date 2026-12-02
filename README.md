ML Systems and GPU Performance:
- Kernel: Fused attention on A100, Metal fusions
- Numerical format: 4.5 bit KV cache, MXFP4, NVFP4, the MLX alignment fix
- Serving: Chained decode bookkeeping, PD transfer fix, prefix reuse measurement
- Accuracy: Perplexity by precision: 4 bit values cost 0.4%, 4 bit keys 32%
