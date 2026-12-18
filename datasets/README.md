# Data used in the five notebooks

The files are small enough to keep with the notebooks. The SHA256SUMS file records their hashes. Run `sha256sum -c SHA256SUMS` inside this directory to check your copy.

## 1A | Review audit

**audit.csv** has 120 review IDs, source categories, language groups, two supplied labels and recorded predictions from the [English SST-2 model](https://huggingface.co/distilbert/distilbert-base-uncased-finetuned-sst-2-english). There is no review text. The adjudication rules and decisions are in Task 2. [Tabe (2023)](https://doi.org/10.36892/ijlts.v4i1.279) examines code mixing in Cameroonian social media. That supports reporting language groups separately. The classroom sample cannot establish how often the shop will receive each type of message.

## 2B and 5A | Cameroon Pidgin

**kamtok-00.parquet to kamtok-05.parquet** together contain 28,159 wes entries from [michsethowusu, English and Cameroon Pidgin MT560](https://huggingface.co/datasets/michsethowusu/english-cameroon-pidgin_sentence-pairs_mt560/tree/cf36f750e61de32f1d1ba2d03b7920de9774ae4f), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The English column was removed. Normalisation, duplicate removal and filtering leave 27,505 sentences. The source is translation material with substantial religious content. [The spoken corpus of Cameroon Pidgin English](https://doi.org/10.1111/weng.12280) describes a different register and discusses the lack of a single written standard.

**xlmr.json** records word pieces from [XLM-R base](https://huggingface.co/FacebookAI/xlm-roberta-base/tree/e73636d4f797dec63c3081bb6ed5c7b0bb3f2089) for individual cleaned spellings. No sentence markers were added. **glove-subset.txt.gz** contains only the matches for the 300 most common forms and the pair words, using English Wikipedia and Gigaword vectors from [Pennington, Socher and Manning, GloVe](https://github.com/stanfordnlp/GloVe), distributed through [Gensim](https://github.com/piskvorky/gensim-data) under the [Public Domain Dedication and License](https://opendatacommons.org/licenses/pddl/1-0/). The subset has no header.

**pairs.csv** records two similar, six unrelated and two related ratings from one reviewer. The 50 AI assessments add 15 similar, 24 unrelated and 11 related pairs. Reasons are in the final column. The combined exploratory comparison uses 17 similar and 30 unrelated pairs. Thirteen related pairs are excluded. The reviewer-only scores use only the eight similar or unrelated ratings. **neighbours.csv** has 30 unrated lists. The candidate groups in the notebook are hypotheses. [APiCS documents Cameroonian usage of broda and pikin](https://apics-online.info/valuesets/18-2). It does not label these pairs. [SimLex-999](https://aclanthology.org/J15-4004/) and [SemEval 2024 Task 1](https://aclanthology.org/2024.semeval-1.272/) illustrate the difference between semantic similarity and wider association. The latter includes several African languages. Neither replaces a Kamtok speaker.

## 3A | Complaint routing

**complaints.csv** combines 300 examples sampled from [PolyAI, BANKING77](https://huggingface.co/datasets/PolyAI/banking77/tree/1846984189f2bc0ac51c6fc3a600fa9e1714e0c6), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with 300 synthetic examples. The English questions were lowercased, numbers and emails masked, and six intents remapped. Each of the 60 written scenarios has five variants. The family ID keeps related variants together. No live customer records were collected.

[MTN Cameroon PIN reset](https://mtn.cm/helppersonal/momo-self-service-pin-reset/), [MoMo tariffs](https://momo.mtn.cm/tarifs/) and [Orange Money Cameroon account support](https://www.orange.cm/fr/assistance/comment-gerer-son-compte-orange-money.html) support the inclusion of PIN and fee enquiries. The six queues, balanced counts and local spelling choices are experimental assumptions.

## 4B | Topic classification

**desks.csv** and **news.npz** share the same row order. Keep them together. The 600 article IDs and desk labels come from [Cameroon Tribune](https://www.cameroon-tribune.cm/) on 18 December 2026. Sections 1, 2, 5, 6, 8 and 3 supplied politics, economics, society, culture, sports and international news respectively. Starting from page 2 of each section, take the first 100 distinct titles with summaries per desk, excluding combined text shorter than 45 characters. The archive changes over time.

The feature matrix contains 1,342 unnamed TF-IDF columns. The 420 training rows alone determined the vocabulary and inverse document frequencies. The notebook regenerates the split from the original row order with seed 42. Under the [publisher's conditions](https://www.cameroon-tribune.cm/cgu.html/fr.html/ct-privacy), no headlines, summaries or vocabulary are included. [CRTV regional stations](https://regionalstations.crtv.cm/) and [Actualités Hebdo](https://crtv.cm/emission/autres-programmes-crtv) give context for the topic mix. The numbers measure news classification, with no evidence yet about transcription errors or actual radio search performance.
