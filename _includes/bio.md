**News:** We have two papers accepted at ICLR 2027. [Online Class Posteriors for Interpretable and Controllable Discrete Diffusion](https://arxiv.org/abs/2611.03454), with Felix Koulischer, Gianni Van de Velde, François Remy, and Chris Develder, shows how to track class probabilities while a discrete diffusion model is generating, and how to use it for logical guidance (AND, OR, NOT), with experiments on images, text and antibody sequences. [Agent Collectives Should Not Detect Their Own Imposters: A Chess Case Study](https://arxiv.org/abs/2605.09027), with Alexandre Le Mercier and Chris Develder, shows that warning collaborating AI agents about possible imposters degrades their decisions, whereas a dedicated external detector avoids this and can quickly adapt to new attacks.
{: .news}

I am an associate professor at the [Internet Technology and Data Science Lab (IDLab)](https://www.ugent.be/ea/idlab/en),
Ghent University - imec, Belgium.
Until a few years ago, I was mainly working on natural language processing (NLP),
but I've always been more interested in the underlying machine learning methods and models than the natural language applications themselves.
As soon as I was appointed assistant professor in 2019, I've initiated an AI research track that goes beyond NLP, with health as a key application area.
I've been very fortunate to gather a group of highly talented PhD students working in that direction, and I'm grateful to the Research Foundation Flanders for funding many of them.

Here are my most recent research tracks:
- **Non-conventional AI techniques:** recent work on [Hopfield Networks and Deep Equilibrium Models](https://proceedings.mlr.press/v255/goemaere24a), and the [ePC technique](https://arxiv.org/abs/2505.20137), which makes it possible to simulate deeper predictive coding networks (ICML 2026). 
- **Neuro-symbolic AI:** progress on [clinical reasoning](https://dl.acm.org/doi/10.1007/978-3-031-66538-7_24) and on [learning treatment policies](https://arxiv.org/abs/2507.20993) from combined tabular and textual clinical data.
- **Causal machine learning:** this track  initiated in a collaboration with [Stijn Vansteelandt](https://www.ugent.be/dass/en/research/vansteelandt) and the [Syndara](https://syndara.ai/Home.html) team at UZ Ghent, investigating the inferential utility of synthetic clinical data (papers at [UAI](https://openreview.net/forum?id=OR9bNsVPWb) and [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/4902603fe8cb095b9ada707a19bd151c-Paper-Conference.pdf)). More recent work includes the [Rank-Learner](https://arxiv.org/pdf/2602.03517) approach for robust ranking of treatment effects (ICML 2026), with [Stefan Feuerriegel](https://www.som.lmu.de/de/fakultaet/personenuebersicht/kontaktseite/stefan-feuerriegel-840c1071.html) (LMU Munich), and on [learning treatment policies](https://arxiv.org/abs/2507.20993) (MLHC 2026) from unstructured data, which uses expert annotations during training to learn which patients benefit most from treatment.
- **Diffusion models:** in collaboration with [Luca Ambrogioni](https://www.artcogsys.com/team/luca) (Radboud University) we explored dynamic guidance strategies for diffusion models, with papers on [negative dynamic guidance](https://arxiv.org/abs/2410.14398) (ICLR 2025), [feedback guidance](https://arxiv.org/abs/2506.06085) (NeurIPS 2025), and [class speciation](https://arxiv.org/abs/2602.09651) (ICML 2026).
More recently, we studied logical guidance of diffusion models, based on posterior tracking (ICLR 2027).
- **AI for drug design:** in collaboration with imec and a number of Flemish biotech companies, we aim to bring our work on controllable generative models and causal machine learning together in protein design. As a first proof-of-concept, our [paper](https://www.biorxiv.org/content/10.64898/2026.06.04.730089v1.full.pdf) at the ICML GenBio 2026 workshop shows the benefits of guiding an inverse folding model by a protein language model. We are currently training diffusion models for antibody structures and sequences. Our [ICLR 2027 paper](https://arxiv.org/abs/2611.03454) on online posterior estimation includes an small antibody example, based on a discrete protein diffusion language model.

Over the last decade, I've been building up and co-leading the Text-to-Knowledge research cluster with prof. [Chris Develder](http://users.atlantis.ugent.be/cdvelder/).
We worked on natural language processing (NLP) in general, for applications in several domains
(the media, health, economics and law). Our current area of focus in NLP is
conversational AI, with a strong emphasis on the use and development of neural language models.
Some examples of recent work include the state-of-the-art biomedical sentence encoder [BioLORD 2023](https://academic.oup.com/jamia/article/31/9/1844/7614965),
the [transtokenization](https://openreview.net/forum?id=sBxvoDhvao#discussion) method for translating monolingual language models,
the work on [Anchored Preference Optimization and Contrastive Revisions](https://arxiv.org/abs/2408.06266) for the alignment of generative language models,
the ideas on [highly efficient unsupervised dialogue structure induction](https://dl.acm.org/doi/10.1007/s10489-024-05455-5), and the work on [extreme multi-label classification in the HR domain](https://arxiv.org/abs/2307.10778). We started looking into LLM safety, with work on [vulnerabilities in Mamba-based language models](https://aclanthology.org/2026.findings-emnlp.556.pdf), and on the [impact of imposters in an LLM collective](https://arxiv.org/pdf/2605.09027).


Here's where I come from. In 2005, I received my M.Sc. degree in electrical engineering at Ghent University, after finishing my final year
at [ETH Zurich](https://www.ethz.ch/en.html), Switzerland.
In 2009, funded by a grant from the [Research Foundation - Flanders](http://www.fwo.be/en/) (FWO),
I obtained my Ph.D. at the Ghent University Department of Information Technology, under the supervision of prof. Daniel De Zutter,
in the area of computational electromagnetics.
Shortly afterwards, I got involved in research on Information Retrieval, in collaboration with
the [Database Group](https://www.utwente.nl/en/eemcs/db/) at the [University of Twente](https://www.utwente.nl/en/) in The Netherlands.
As a post-doc, I was heavily involved in getting project funding and managing projects mainly in the media sector.
Gradually, my interests moved to Natural Language Processing, and machine learning and AI in general.
It was my research stay in 2016 at University College London, in prof. Sebastian Riedel's Machine Reading lab,
that made me decide to continue my career as an academic researcher.
