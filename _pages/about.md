---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<!--
Hi, nice to e-meet you! My name is Edwin Lim and I am currently a first-year Electrical and Computer Engineering PhD student working with [James Hoe](https://users.ece.cmu.edu/~jhoe/doku/doku.php) and [Akshitha Sriraman](https://users.ece.cmu.edu/~asrirama/) at Carnegie Mellon University. My research interests lie at the **intersection of computer systems and hardware, with a focus on making modern Machine Learning (ML) applications more efficient and sustainable.** Specifically, my most recent research evaluates the potential of second-life GPUs and geographically distributed workload scheduling for more sustainable ML inference.
-->

My name is Edwin Lim, and I am an AI Systems Software Engineer at [MangoBoost](https://www.mangoboost.io/). My research interests lie in **making LLM inference energy-efficient across the computing stack, from GPU kernels and the serving engine to the accelerator itself.** I approach this from both sides of the chip.

<!--
I completed my undergraduate studies in Electrical Engineering and Computer Science at UC Berkeley (Class of 2023), where I was fortunate to work with [Sagar Karandikar](https://sagark.org/) and [Krste Asanović](https://people.eecs.berkeley.edu/~krste/) on computer architecture research within the [SLICE Lab](https://slice.eecs.berkeley.edu/). Here, **I focused on enabling [multi-FPGA accelerated simulation of large-scale RTL designs](https://people.eecs.berkeley.edu/~ysshao/assets/papers/ISCA2024-FireAxe.pdf) and building [hardware (de)compression accelerators for hyperscale SoCs](https://dl.acm.org/doi/pdf/10.1145/3579371.3589074).**

Currently, I am on leave from my PhD to work at... [TBD]

The best way to reach me is through email at **eglim [at] andrew [dot] cmu [dot] edu.**
-->

At MangoBoost, I build LLM inference systems and contribute a subset of my work to upstream [vLLM](https://github.com/vllm-project/vllm), where **my [prefill/decode disaggregation work](/oss/) raised AMD's MI300X performance above NVIDIA's H100 on the InferenceX benchmark for DeepSeek-R1.** I am also currently upstreaming [decode context parallelism (DCP)](/oss/) support for DeepSeek-V4.

I received my M.S. in Electrical and Computer Engineering from Carnegie Mellon University in 2026, advised by [James Hoe](https://users.ece.cmu.edu/~jhoe/doku/doku.php). [My thesis](/files/Energy_Efficient_Speculative_Decoding_for_Large_Language_Model_Inference.pdf) showed that speculative decoding, which earlier work found to increase energy consumption per token, actually saves energy on newer mixture-of-experts model architectures.

I completed my undergraduate studies in Electrical Engineering and Computer Sciences at UC Berkeley (Class of 2023), where I was fortunate to work with [Sagar Karandikar](https://sagark.org/) and [Krste Asanović](https://people.eecs.berkeley.edu/~krste/) on computer architecture research within the [SLICE Lab](https://slice.eecs.berkeley.edu/). Here, **I focused on enabling [multi-FPGA accelerated simulation of large-scale RTL designs](https://people.eecs.berkeley.edu/~ysshao/assets/papers/ISCA2024-FireAxe.pdf) and building [hardware (de)compression accelerators for hyperscale SoCs](https://dl.acm.org/doi/pdf/10.1145/3579371.3589074).**

The best way to reach me is through email at **edwinlim0919 [at] gmail [dot] com.**

<!--
Technical Interests
======
In general, **I love working at the intersection of hardware and software to make things run quickly, efficiently, and scalably.** In the distant past, I was primarily rooted in computer architecture, until I realized I have to write code in order for the chips I build to be useful (haha). The following topics, in particular, excite me greatly. The intersection of these fields is where I prefer to work.
- Computer architecture and systems
- Machine learning
- Sustainable computing
- Hyperscale systems
-->

<h1 style="margin-top: 1.5em;">Technical Interests</h1>

In general, **I love working at the intersection of hardware and software to make things run quickly, efficiently, and scalably.** In the distant past, I was primarily rooted in computer architecture, until I realized I have to write code in order for the chips I build to be useful (haha). The following topics, in particular, excite me greatly. The intersection of these fields is where I prefer to work.
- Energy-efficient LLM inference
- ML systems and serving engines
- Computer architecture and accelerators
- Open-source software and hardware