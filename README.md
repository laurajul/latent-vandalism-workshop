# Latent Vandalism: The Joy of Productive Damage to Text-to-Image Synthesis Pipelines

**Workshop Materials by Laura Wagner**

## Abstract

Text-to-image models have evolved into sophisticated engines of **template culture** (Grund and Scherffig 2025), systems trained to reproduce standardized aesthetics. Fatigued by the constant flood of polished results and the arms race for images benchmarked on visual coherence, commercial value and consumer-friendliness, this workshop explores once again the charm of **AI weirdness** (Shane 2019) – the failure in generative AI and the epistemic value of **productive damage**.

Drawing inspiration from **glitch studies** (Menkman 2011), we embrace glitches and artifacts as revelatory moments. Through gently violating the consumer-friendly, polished norms meant to please, we surface the model's implicit assumptions about how things are *supposed* to look. Participants will work directly with **Diffusion Transformers (DiT)** (Peebles and Xie 2023), focusing on the role of embeddings in image-text correlation from embedding space to latent space back into pixel space. Through hands-on meddling with the pipeline, we'll systematically damage and reconfigure the semantic substrate that guides image generation, deliberately perturbing inputs to understand this system's sensitivity and dynamics.

This **counterfactual, gently adversarial approach** positions productive damage as a research method. Building on the notion of **material intimacy** (Cole and Grierson 2026), where breaking a model's internal mechanisms becomes a creative probe, we use **iatrogenic techniques** on text-to-image models to probe the layers of **technological inscription** (Latour 1992) embedded in these systems. Values, design choices, and visual norms inscribed become legible where the system breaks down. By deliberately coaxing the model into failure, we trace the contours of what has been encoded into them.

## References

Cole, Adam, and Mick Grierson. 2026. "AttentionBender: Manipulating Cross-Attention in Video Diffusion Transformers as a Creative Probe." arXiv preprint arXiv:2604.20936. https://arxiv.org/abs/2604.20936.

Grund, Matthias, and Lasse Scherffig. 2025. "Infinite Boredom: Generative AI as Template Culture." In *un/learn ai: Navigating AI in Aesthetic Practices*, edited by Florian Jenett. https://doi.org/10.25358/openscience-11830.

Latour, Bruno. 1992. "Where Are the Missing Masses? The Sociology of a Few Mundane Artifacts." In *Shaping Technology/Building Society: Studies in Sociotechnical Change*, edited by Wiebe E. Bijker and John Law, 225–258. Cambridge, MA: MIT Press.

Menkman, Rosa. 2011. *The Glitch Moment(um)*. Network Notebooks 04. Amsterdam: Institute of Network Cultures.

Peebles, William, and Saining Xie. 2023. "Scalable Diffusion Models with Transformers." In *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)*, 4195–4205.

Shane, Janelle. 2019. *You Look Like a Thing and I Love You: How Artificial Intelligence Works and Why It's Making the World a Weirder Place*. New York: Voracious / Little, Brown.

---


## Workshop Structure

The workshop runs over two sessions and is held online, using a Google Colab notebook. All materials, setup instructions and the notebook link are on the workshop website: [Latent Vandalism Workshop](https://laurajul.github.io/latent-vandalism-workshop/)

### Before the Workshop

- Open the workshop notebook in Google Colab. You need a Google account; a throwaway account is fine.
- Save your own copy (*File → Save a copy in Drive*) and bookmark it.
- When you run the notebook, allow access to Google Drive. It links the shared model folder and saves your outputs.
- A second screen, or a split-screen setup, helps you follow the walkthrough and work in the notebook at the same time.

### Session 1: Introduction and Hands-on

1. **Lecture** (~30 min): template culture, AI weirdness, glitch studies, and productive damage as a research method.
2. **Hands-on notebook session:** working with a Diffusion Transformer pipeline, and perturbing embeddings between text, latent and pixel space.
3. **Introduction to the task** (see below).

### Between Sessions: Task

#### Main Task: Curious Encounter

Bring **one unexpected behavior or unintended use of an AI system**. It can be something you ran into yourself or something you found online.

Hand in:
- **One piece of documentation:** a screenshot, a short screen recording, a photo, or a link.
- **Three sentences:**
  1. What did you ask or do?
  2. What happened?
  3. What does it reveal about the system or service, such as its assumptions, guardrails, training or design choices?

You'll present it in **under 3 minutes**.


