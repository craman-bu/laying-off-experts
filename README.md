# Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models

**Chinmayee Raman, Haolin Yang, Reza Rawassizadeh**
Department of Computer Science, Metropolitan College, Boston University

📄 **[Read the paper (PDF)](laying_off_experts_preprint.pdf)** — manuscript in preparation.

## Abstract

Whether the experts of sparse Mixture-of-Experts (MoE) language models specialize by domain is debated. We study OLMoE-1B-7B with disjoint biomedical, legal and general-text corpora, using two saliency scores, activation rate and REAP. We test layer-wise routing divergence against a resampled noise floor, prune experts by domain at ratios from 2% to 50%, and ablate routing-defined expert groups against matched controls. Biomedical and legal routing diverge from general text and from each other in every layer. Under uniform allocation, removing 25% of the experts by a domain's own ranking raises in-domain perplexity by only 7% to 15% over the unpruned model, whereas random pruning raises it by about 52%. Accuracy holds up less well. It shows no clear loss up to 12.5% to 16% removal in most cases, but at 25% it is 7 to 13 points below the unpruned model, so a small perplexity increase does not guarantee task accuracy. In both ablation designs, removing a domain's own expert group raises its perplexity 2 to 15 times more than removing matched controls. Physical pruning reduces memory nearly in proportion to the experts removed, without changing per-token compute.

## Related work by the authors

- **MoEXViz** — interactive visualizations of sparse Mixture-of-Experts routing (VISxAI workshop, IEEE VIS 2026): [paper (arXiv:2611.35407)](https://arxiv.org/abs/2611.35407) · [live demo](https://resource-efficient-ai-lab.github.io/MoEXViz/) · [code](https://github.com/Resource-Efficient-AI-Lab/MoEXViz)

## Citation

```
Raman, C., Yang, H., & Rawassizadeh, R. (2026).
Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models.
Manuscript in preparation.
```
