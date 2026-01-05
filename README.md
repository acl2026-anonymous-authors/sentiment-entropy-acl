# Sentiment Polarity Entropy (Anonymous Version)

## 1. Overview

This project investigates sentiment polarity entropy by analysing lexical items across multiple corpora and computing entropy-based sentiment distributions using Orange Data Mining. The goal is to quantify the degree of semantic stability or variability of lexical items in relation to positive, negative and neutral sentiment, based on evidence from corpus data. The repository contains the computational workflow, datasets, extracted concordances and visualisations required to reproduce the analyses.

Licensing information for code and data will be provided after the review process.

## 2. Objectives

The project aims to:

construct a corpus-based resource for analysing sentiment polarity entropy;

extract lexical occurrences and concordances from large-scale corpora;

compute probabilistic sentiment distributions for each lexical item;

calculate entropy as a measure of dispersion across polarity classes;

visualise polarity distributions and entropy groupings using Orange Data Mining;

provide a reproducible and extensible framework for research in sentiment analysis and lexical semantics.

## 3. Data Components
3.1 Lexicons

The repository includes lexical datasets for multiple parts of speech:

nouns

verbs

adjectives

adverbs

Each file contains the lexical items evaluated for polarity entropy together with associated probability and entropy values.

3.2 Corpora

The following corpus-derived resources are included:

Triclass Polarity Corpus: positive / negative / neutral probability distributions

Polarity Entropy Corpus: entropy values derived from the distributions

Occurrences / Concordances Corpus: concordances used as the empirical basis for probability estimation

Additional supplementary materials (e.g., full concordances, annotations, workflow resources) are provided in an anonymised external archive for review purposes. Persistent identifiers and author-identifying metadata will be restored after acceptance.

3.3 Orange Workflow

An Orange Data Mining workflow is included. The pipeline imports polarity-probability data, computes and normalises entropy values, generates two-dimensional scatterplots (median POS vs. median NEG probabilities), applies entropy-based colour coding, and produces density-enhanced visualisations of the polarity space.

## 4. Visualisation

The project provides visualisations representing polarity probability distributions for individual lexical items. Typical plots place median positive probability on the x-axis and median negative probability on the y-axis, with colour encoding entropy intervals. These visualisations support the analysis of polarity asymmetry, ambiguity and semantic clustering.

## 5. Methodology
5.1 Data Extraction

Corpus occurrences were obtained programmatically through a corpus query environment. For each lexical item, concordance contexts were retrieved using seed word lists derived from sentiment lexicons. Automation scripts used in this step are included in the repository.

5.2 Sentence Segmentation and Context Extraction

The corpus was segmented into sentences using an NLP pipeline. For each occurrence, the workflow:

identifies the sentence containing the target lexical item,

extracts a contextual window (previous sentence, target sentence, following sentence),

exports the resulting dataset for downstream analysis.

5.3 Sentiment Analysis

Sentiment polarity (POS / NEU / NEG) is computed using a transformer-based trinary sentiment classifier for Spanish. The classifier outputs probability scores for each sentiment class. The corresponding implementation scripts are provided in the repository.

5.4 Probability Computation

For each lexical item, sentiment probabilities
P(POS), P(NEG), P(NEU)
were derived from corpus frequencies and normalised across classes.

5.5 Entropy Calculation

Entropy values were computed using Shannon’s entropy:

H = −∑i.Pi.log2.​Pi​

Higher entropy values indicate greater dispersion across sentiment classes, whereas lower values indicate stronger polarity association.

5.6 Visualisation and Analysis

Datasets were imported into Orange Data Mining to generate scatterplots and density fields. Entropy groups were incorporated into the visual layer to highlight semantic tendencies across lexical categories.

## 6. Repository Structure
/data
    lexical probability and entropy datasets

/orange
    workflow project file

/figures
    polarity distribution visualisations

/scripts
    automation and processing utilities

## 7. Usage Instructions
7.1 Running the Orange Workflow

Install Orange Data Mining.

Open the workflow file provided in the repository.

Load the CSV datasets.

Execute the workflow to reproduce entropy calculations and visualisations.

7.2 Reproducibility and Adaptation

The workflow and datasets may be adapted to:

extend lexical inventories,

incorporate additional corpora,

adjust entropy thresholds,

explore alternative visualisation strategies,

integrate other sentiment classification resources.

## 8. Citation (Blinded for Review)

Citation details and persistent identifiers are intentionally omitted to preserve anonymity and will be reinstated after the review process.

## 9. Tools and Resources

This project makes use of:

a corpus query environment for concordance extraction,

Orange Data Mining for analysis and visualisation,

NLP tools for segmentation and sentiment classification.
