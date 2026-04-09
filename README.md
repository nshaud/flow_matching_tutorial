# Flow Matching tutorial

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nshaud/flow_matching_tutorial/blob/master/)

📓 This notebook implements a standalone version of conditional flow matching. In particular, it illustrates some of the most common concepts and applications related to flow matching for image processing:
- various types of coupling (independent, minibatch OT, data-dependent),
- latent flow matching,
- an example application for super-resolution.

It aims to present the core ideas without the bells and whistles, focusing on implementation clarity with as few lines of codes as possible.

It was first presented at the [🛰️ AI4EO Spring School 2026](https://www-obelix.irisa.fr/ai4eo-spring-school-2026/) in Vannes.

🔗 This tutorial takes inspiration from many sources, including (but not restricted to):
- [Annotated Flow Matching for Generative Modeling](https://github.com/lebellig/flow-matching) from Georges Le Bellier
- [TorchCFM](https://github.com/atong01/conditional-flow-matching) from Alexander Tong and Kilian Fatras
- [A Visual Dive into Conditional Flow Matching](https://dl.heeere.com/conditional-flow-matching/blog/conditional-flow-matching/) from Anne Gagneux, Ségolène Martin, Rémi Emonet, Quentin Bertrand and Mathurin Massias.
- [An introduction to Flow Matching](https://mlg.eng.cam.ac.uk/blog/2024/01/20/flow-matching.html#acknowledgments) from Tor Fjelde, Emile Mathieu and Vincent Dutordoir.

These links are a must-read if you're interested by getting more in depth with flow matching and its numerous variants.

*🚀 Note: a GPU is strongly recommended to run the notebook, at least for the final parts on latent flow matching and data-dependent flow matching for super-resolution.*