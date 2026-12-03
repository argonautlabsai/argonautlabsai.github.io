# Argonaut Labs

Public website and reproducible research notes for local AI inference. The site is static HTML, CSS and JavaScript, published with GitHub Pages at [argonautlabs.ai](https://argonautlabs.ai/).

## Run Kimi K3.1 Pro locally on one GPU

**New installation:** [Get the engine, prepare the weights and run Kimi](https://argonautlabs.ai/guides/install-kimi-k31.html).

[**Argodrive DS4 Kimi K3.1**](https://github.com/argonautlabsai/argodrive-ds4-kimi-k3.1) is the integrated Linux/CUDA engine. The Kimi port, NVMe expert streaming, caches and weight-preparation tools are included. Build that repository and prepare the separately downloaded model weights; no separate upstream ds4 or Argodrive Mac app installation is required. It is currently a source release, not a prebuilt installer.

Our [Kimi K3.1 Pro guide](https://argonautlabs.ai/research/kimi-k31-single-gpu.html) documents an experimental CUDA port tested on one 96 GB RTX PRO 6000 Blackwell, with experts streamed from NVMe. It includes hardware, build instructions, benchmark definitions and validation limits.

- [Kimi K3.1 engine, based on Salvatore Sanfilippo’s ds4](https://github.com/argonautlabsai/argodrive-ds4-kimi-k3.1)
- [How the build works](https://argonautlabs.ai/research/kimi-k31-build.html): the machine, what sits where, a schematic of one token through the cards, the RAM pool and the drives, and notes for anyone writing about it.
- [November 19 measurements, two cards](https://argonautlabs.ai/research/kimi-k31-2026-11-19.json): 5.52 tok/s on the raw financial prompt with the drafter and the layers split between two RTX PRO 6000 (3.87 on one card the same day), 2.97 without the drafter (2.04 on one).
- [Amazon Ergo on a MacBook Pro at 2.4 tok/s, 3 December](https://argonautlabs.ai/research/ergo-m5-max.html): 1.1T parameters, 583 GiB in the released 4-bit build, on a MacBook Pro M5 Max with 128 GB; the experts are read from NVMe as the router picks them, and a chat reply is generated at 2.40–2.41 tok/s with three NVMe drives against 1.40 from the internal SSD alone, the same output in every run. [Runs as JSON](https://argonautlabs.ai/research/ergo-2026-12-03.json).
- [Qwen3.8-Flash-Next at 476 tok/s on two GPUs, 2 December](https://argonautlabs.ai/research/qwen38-two-gpus.html): the model fits one 96 GB card; with both cards on every token a code rewrite is written at 476 tok/s against 318 on one card, prose at 203 against 164, and 172 against 144 with no drafter, the same text as plain decoding on one card.
- [DeepSeek V4.1 Flash at 111 tok/s on two GPUs, 22 November](https://argonautlabs.ai/research/deepseek-v41-two-gpus.html): both cards on every layer and DeepSeek’s own DSpark drafter; a 6,051-token prompt read at 1,688–1,727 tok/s and its 600-token JSON answer written at 111.2–111.9 tok/s (79.9–80.5 without the drafter), the same output either way. [Runs as JSON](https://argonautlabs.ai/research/deepseek-2026-11-22.json).
- [DeepSeek V4.1 Flash on two cards, 18 November](https://argonautlabs.ai/research/deepseek-2026-11-18.json): 44.6–45.9 tok/s decode against 21.0–21.9 on one card, 47.7–49.2 with the caches loaded at start-up.
- [November 11 measurements](https://argonautlabs.ai/research/kimi-k31-2026-11-11.json): 3.79 tok/s on the raw financial prompt with the drafter, 1.97 without, on four NVMe devices; 120 tok/s (6,769-token prompt; 40.8 at 1,512 tokens) is prefill, not decode. The short-chat test measures 2.01–2.02 tok/s; historical results remain in the article.
- Current sparse-attention release: context caches measured at 4k, 8k and 16k; long-prompt decode 1.54–1.56 tok/s. Equivalence to Moonshot’s reference implementation has not been validated.
- [Apple silicon benchmark archive](https://argonautlabs.ai/research/apple-silicon-results.html): preserved drive ladders and tables for the earlier models.

## Other projects

- [DS4 Argodrive](https://github.com/argonautlabsai/ds4-argodrive): DeepSeek V4.1 streaming experiments on Apple silicon and CUDA.
- [Deltafin fork](https://github.com/argonautlabsai/deltafin): Kimi K3 on Apple silicon, based on gavamedia/deltafin.
- [Argodrive](https://github.com/argonautlabsai/argodrive): SSD layout, scheduling, measurement and monitoring tools.
- [GLM-5.3 measurements](https://argonautlabs.ai/research/glm.html).

## Site maintenance

Serve this directory with a static HTTP server to preview it. Research pages and their JSON evidence live in `research/`. Keep their stable URLs and original benchmark data when updating presentation. Use `sitemap.xml` for the canonical article URLs and `robots.txt` for crawl policy. Changes to the sitemap’s `lastmod` values should reflect actual page updates.

Published results describe the stated hardware, workload and timing definition; they are not guarantees for another machine. Engine credits and validation limits remain linked alongside each result.

Website measurement is documented in [Analytics](docs/ANALYTICS.md), including daily visitors, referral sources, per-repository GitHub clicks and consent controls. The public [privacy page](https://argonautlabs.ai/privacy.html) explains visitors’ choices.
