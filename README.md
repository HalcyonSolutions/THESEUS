# THESEUS

## Theseus in the Graph: Towards Traceable Multi-Hop Graph Navigation

**THESEUS** is a framework for studying multi-hop Knowledge Graph Question Answering (KGQA) as **question-conditioned graph navigation**.

Rather than evaluating only whether a model reaches the correct answer, THESEUS makes the reasoning process explicit: given a **natural-language question**, a **starting entity**, and a **knowledge graph**, an agent must navigate the graph hop by hop to reach a valid answer.

This formulation enables evaluation of both:

- **Answer correctness** — did the agent reach the correct answer?
- **Path fidelity** — did it follow the reasoning trajectory supported by the question?

![Theseus in the Graph: Multi-Hop KG Navigation](agent_navigation.gif)

The resulting trajectories expose the sequence of **entities and relations** used during reasoning, making it possible to distinguish successful navigation from cases where a model arrives at the right answer through an incorrect or unintended path.

> **Paper:** [*Theseus in the Graph: Towards Traceable Multi-Hop Graph Navigation*](https://arxiv.org/abs/2609.14528)  
> Eduin E. Hernandez, Luis F. Garcia, Nurassyl Askar, Sergio A. Diaz, Stefano Rini  
> **arXiv:** [2609.14528](https://arxiv.org/abs/2609.14528)
---

## Resources

This repository is the central landing page for the datasets, adapted models,
checkpoints, and evaluation resources used in THESEUS.

### Datasets

#### THESEUS Dataset Releases

| Dataset | Description | Resource |
| --- | --- | --- |
| **KINSHIP** | Small controlled navigation-ready KGQA benchmark with 1–3 hop questions, annotated reference reasoning paths, and controlled paraphrases | [Hugging Face](https://huggingface.co/datasets/HalcyonSolutions/Kinship) · [GCS mirror](https://storage.googleapis.com/halcyon_data/multihop_ds/datasets/Kinship/index.html) |
| **MQuAKE-ST** | Large static navigation-ready variant of MQuAKE with 1–4 hop questions, a fixed Wikidata-derived graph, verified relation-chain templates, paraphrases, and single- and multi-answer settings | [Hugging Face](https://huggingface.co/datasets/HalcyonSolutions/MQuAKE-ST) · [GCS mirror](https://storage.googleapis.com/halcyon_data/multihop_ds/datasets/MQuAKE_ST/index.html) |

The released datasets use explicit topic entities and materialized KGs so that
both terminal-answer quality and executed graph trajectories can be evaluated
under a reproducible navigation setting.

#### Additional Navigation-Ready Benchmarks

We also provide navigation-ready versions of established multi-hop KGQA
benchmarks used in our experiments and subsequent evaluations. These datasets
were **not created by the THESEUS authors**. The original dataset sources are
linked below alongside the corresponding THESEUS-formatted versions.

| Dataset | Original source | THESEUS resource |
| --- | --- | --- |
| **MetaQA** | [yuyuz/MetaQA](https://github.com/yuyuz/MetaQA) | [GCS](https://storage.googleapis.com/halcyon_data/multihop_ds/datasets/MetaQA/index.html) |
| **PQ-Reconstructed / PQL-Reconstructed** | [zmtkeke/IRN – PathQuestion](https://github.com/zmtkeke/IRN/tree/master/PathQuestion) | [Reconstruction Pipeline](https://github.com/HalcyonSolutions/PathQuestion-Family) |
| **CWQ-Composition** | [ComplexWebQuestions v1.1](https://www.tau-nlp.sites.tau.ac.il/compwebq) | [Reconstruction Pipeline](https://github.com/HalcyonSolutions/CWQ-Composition) |
| **WC2014** | [zmtkeke/IRN – WC2014](https://github.com/zmtkeke/IRN/tree/master/WC2014) | Coming soon |

> **Dataset attribution.** These benchmarks retain their original authorship. The
> linked THESEUS resources provide navigation-ready datasets or reproducible
> reconstruction pipelines, depending on the availability and redistribution
> permissions of the original datasets. The PathQuestion reconstruction
> references the original IRN release through a pinned Git submodule rather
> than redistributing its data. The CWQ-Composition pipeline downloads the original
> CWQ v1.1 and Freebase inputs and reconstructs the benchmark locally without
> redistributing upstream data or generated datasets. Please cite the original
> publications and respect their applicable licensing terms.


### Quickstarts and Interactive Navigation

The following Hugging Face Spaces provide dataset quickstarts and an interactive KGQA navigation challenge.

| Resource | Description |
| --- | --- |
| [**Kinship Quickstart**](https://huggingface.co/spaces/muttsurini/Kinship-Quickstart) | Browse QA examples, reference paths, and dataset loading instructions |
| [**MQuAKE-ST Quickstart**](https://huggingface.co/spaces/muttsurini/MQuAKE-ST-Quickstart) | Explore single- and multi-answer QA records, relation chains, and dataset loading instructions |
| [**KGQA Navigation Challenge**](https://huggingface.co/spaces/HalcyonSolutions/KGQA-Navigation-Challenge) | Navigate Kinship or MQuAKE-ST graphs manually to answer canonical or paraphrased questions |


### Adapted Navigation Models

| Model | Navigation paradigm | THESEUS implementation |
| --- | --- | --- |
| **MINERVA** | Reinforcement-learning graph navigation | [HalcyonSolutions/MINERVA](https://github.com/HalcyonSolutions/MINERVA) |
| **MultiHopKG** | Reinforcement-learning graph navigation adapted from MultiHopKG | [HalcyonSolutions/MultiHopKG-NLP](https://github.com/HalcyonSolutions/MultiHopKG-NLP) |
| **SQUIRE** | Sequence-to-sequence path generation | [HalcyonSolutions/SQUIRE](https://github.com/HalcyonSolutions/SQUIRE) |

### Pretrained Checkpoints

Pretrained checkpoints corresponding to the experiments reported in the paper
are provided below.

Each released checkpoint page provides the model archives, saved run
configurations, evaluation artifacts, SHA-256 checksums, and licensing
information.

| Model | KINSHIP | MQuAKE-ST Single | MQuAKE-ST Multi | MetaQA |
| --- | :---: | :---: | :---: | :---: |
| **MINERVA** | [Available](https://storage.googleapis.com/halcyon_data/multihop_ds/conferences/all/minerva/kinshiphinton/index.html) | [Available](https://storage.googleapis.com/halcyon_data/multihop_ds/conferences/all/minerva/mquake_st/single_answers/index.html) | [Available](https://storage.googleapis.com/halcyon_data/multihop_ds/conferences/all/minerva/mquake_st/multi_answers/index.html) | [Available](https://storage.googleapis.com/halcyon_data/multihop_ds/conferences/all/minerva/metaqa/index.html) |
| **MultiHopKG** | Coming soon | Coming soon | Coming soon | Coming soon |
| **SQUIRE** | Coming soon | Coming soon | Coming soon | Coming soon |

The checkpoint archives preserve the trained model together with the effective
configuration and evaluation artifacts from the corresponding experimental run.
See the individual checkpoint pages for archive contents, loading instructions,
checksums, and license information.

For **frozen small language model (SLM) graph navigation**, including iterative
KGQA navigation and path-fidelity evaluation, see the
[SLM KGQA navigation project](https://github.com/HalcyonSolutions/LLM_KGQA).

---

## What is THESEUS?

Traditional multi-hop KGQA evaluation primarily asks whether a system predicts
the correct answer. THESEUS instead treats reasoning as an explicit navigation
problem:

```text
Natural-language question
          +
     Topic entity
          +
    Knowledge graph
          |
          v
 Question-conditioned
   navigation policy
          |
          v
e0 --r1--> e1 --r2--> ... --rn--> answer
          |
          v
Answer correctness + Path traceability
```

THESEUS evaluates both:

- **Answer ranking:** MRR and Hits@1
- **Path traceability:** PED, RED, F1_SG, and F1_Rel

The adapted models replace their original symbolic query interfaces with
natural-language question conditioning while preserving their underlying
navigation architectures. The reasoning horizon is separated from the
underlying question hop length, allowing questions of different depths to be
evaluated under a common traversal budget.

---

## Dataset Summary

| Dataset | Knowledge Domain | Graph Origin | Entities | Relations | Triples | QA Instances | QA setting | Hop lengths | Reference paths |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- | :---: | :---: |
| **KINSHIP** | Family | Original (synthetic) | 24 | 12 | 112 | 780 | Single-answer | 1–3 | Yes |
| **MQuAKE-ST** | General | Wikidata | 38,516 | 665 | 724,141 | 29,081 (SA); 21,979 (MA) | Single- and multi-answer | 1–4 | Yes |
| **MetaQA** | Movies | WikiMovies | 43,234 | 9 | 133,582 | 407,513 | Multi-answer | 1-3 | **No** |
| **PQ-Reconstructed** | Biographical | Freebase | 2,256 | 13 | 3,377 | 7,105 | Multi-answer | 2–3 | Yes |
| **PQL-Reconstructed** | General | Freebase | 6,505 | 411 | 5,597 | 2,114 | Multi-answer | 2–3 | Yes |
| **CWQ-Composition** | General | Freebase | 104,638 | 450 | 673,581 | 12,032 | Multi-answer | 1–5 | Yes |
| **WC2014** (reference) | Football | FIFA 2014 player data (DataHub) | 1,127 | 10 | 6,482 | 7,954 | Multi-answer | 1–2 | Yes |

Knowledge Domain describes the subject matter; Graph Origin identifies the upstream graph or data collection, independently of reconstruction and QA preprocessing.

QA Instances counts question instances across all splits, rather than answers or reference paths. MQuAKE-ST reports single-answer (SA) and multi-answer (MA) settings separately. PQ/PQL counts refer to reconstructed QA instances, not released QA records or structural families.

**WC2014 (WorldCup2014)** is included for reference only. Its statistics describe the mixed 1–2-hop path-query subset and released navigation graph used in our analysis, not the entire original QA dataset. The original KG was constructed from [FIFA 2014 player data](https://datahub.io/dataset/fifa-world-cup-2014-all-players). A THESEUS reconstruction pipeline is not yet available.

**PQ-Reconstructed** and **PQL-Reconstructed** denote the navigation-ready reconstructions of PathQuestion (PQ) and PathQuestion-Large (PQL), respectively, with family-controlled splits and explicit reference paths. PQ focuses on biographical facts, including family relationships and personal attributes.

For **KINSHIP** and **MQuAKE-ST**, 1-hop questions are reserved for training in
the mixed-hop setting. These releases include explicit reference reasoning paths,
enabling evaluation of both terminal-answer correctness and executed trajectory
fidelity.

**MetaQA** provides question-answer supervision but does not include reference
reasoning paths.

**CWQ-Composition** reconstructs 12,032 composition QA instances and 63,588
reference trajectories over a separate Freebase-derived KG. All 1-hop and
5-hop questions occur exclusively in the training split, while the development
and test splits contain only 2–4-hop questions. Its graph is
benchmark-conditioned using released queries from all splits; test answers
are reconstructed from Freebase rather than taken from official withheld
annotations.

See the individual dataset pages for construction and preprocessing details,
split statistics, licensing, checksums, and machine-readable metadata.

---

## Citation

If you use THESEUS, the released datasets, the reconstruction pipelines, or
the evaluation protocol, please cite:

```bibtex
@article{hernandez2026theseus,
  author  = {Hernandez, Eduin E. and Garcia, Luis F. and Askar, Nurassyl and Diaz, Sergio A. and Rini, Stefano},
  title   = {Theseus in the Graph: Towards Traceable Multi-Hop Graph Navigation},
  journal = {arXiv preprint arXiv:2609.14528},
  year    = {2026}
}
```

When using **Kinship (KGQA)**, please also cite the original UCI **Kinship** work listed on the [Kinship_dataset_page](https://storage.googleapis.com/halcyon_data/multihop_ds/datasets/Kinship/index.html)

When using **MQuAKE-ST**, please also cite the original **MQuAKE** and
**MQuAKE-Remastered** works as listed on the
[MQuAKE-ST dataset page](https://storage.googleapis.com/halcyon_data/multihop_ds/datasets/MQuAKE_ST/index.html).

When using **CWQ-Composition**, please also cite Alon Talmor and Jonathan Berant (2018), [*The Web as a Knowledge-base for Answering Complex Questions*](https://aclanthology.org/N18-1059/), and attribute Freebase and CleverThis as described in the [reconstruction repository](https://github.com/HalcyonSolutions/CWQ-Composition).

When using the adapted model implementations, please also cite the
corresponding original **MINERVA**, **MultiHopKG**, or **SQUIRE** paper.
