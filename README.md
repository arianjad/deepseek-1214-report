# DeepSeek V4.1 Flash 1214 on one RTX 5090

**[Open the interactive report](https://arianjad.github.io/deepseek-1214-report/)**

**New, 17 December: [the full weights, sped up](https://arianjad.github.io/deepseek-1214-report/full-weight/).** The original model now writes about 18 tokens per second with its own expert choices. A rule that skips weak experts adds 36%, with a small change in the output.

We measured nine quantizations on one PC and ran a separate experiment with the native weights on two SSDs.

- [Compare speed, file size and next-token fidelity](https://arianjad.github.io/deepseek-1214-report/#plots). Switch between a worked explanation, an essay and a Python task with reasoning.
- [See the memory split](https://arianjad.github.io/deepseek-1214-report/#placement). Switch between the experts assigned to the GPU, system RAM and SSD, and the contents of each complete file.
- [Inspect the two-drive experiment](https://arianjad.github.io/deepseek-1214-report/#native). Compare the time to finish long answers with the short runs that isolated the effect of splitting reads.

The two experiments used different prompts and settings. Compare speeds within each experiment. Kullback–Leibler divergence measures how closely a quantized model follows the native next-token probabilities. Task success requires a separate test.

The [HTML file](index.html) includes the plots, tables and methods. It also works offline in a browser.
