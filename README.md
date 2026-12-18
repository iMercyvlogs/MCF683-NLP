# MCF683 | NLP for Neural Networks

Five Cameroonian case studies from Weeks 1 to 5. Each folder contains one Jupyter notebook. Open it on GitHub to read the saved outputs, or use the links below to jump to a project. Every handbook step has a task number, title and goal.

| Week | Notebook | Decision |
| --- | --- | --- |
| 1 | [1A · Customer reviews](Project-1A/project.ipynb) | Can a shop trust the same sentiment model across three language groups? |
| 2 | [2B · Kamtok tokenisation](Project-2B/project.ipynb) | How much does a local BPE vocabulary shorten the input? |
| 3 | [3A · Mobile money](Project-3A/project.ipynb) | Which queue should handle the message? |
| 4 | [4B · Radio archive](Project-4B/project.ipynb) | Is a neural classifier worth using for topic search? |
| 5 | [5A · Word embeddings](Project-5A/project.ipynb) | What do the nearest words tell us about this corpus? |

## Reproduce the experiments

Use Python 3.12 on Linux with a CPU. Create a virtual environment and install the versions in [requirements.txt](requirements.txt) with pip. Open the repository in a Jupyter-compatible editor, select that environment as the kernel and start a fresh kernel for each notebook. Set PYTHONHASHSEED to 42 before launching Jupyter for the closest reproduction of the embedding run. Run the cells from the top. The working directory can be the repository or the project folder.

The first run requires internet access. The notebooks cache the downloads and review sheets in the ignored `private/` directory. Keep that folder on your computer. The recorded results reflect the specified sources and splits. Do not tune on the test sets.

| Input | Preparation and limits |
| --- | --- |
| 1A | Place the course file `reviews.csv` in `private/`. It must contain the original 120 IDs, two labels, text, group and source. The original contributor count, consent and independence of labels are unknown. The notebook lists disagreements by ID. |
| 2B and 5A | Both use the same pinned [MT560 release](https://huggingface.co/datasets/michsethowusu/english-cameroon-pidgin_sentence-pairs_mt560), by michsethowusu, CC BY 4.0. The notebooks extract and normalise the wes column. Project 2B learns BPE on the training partition. Project 5A uses the full cleaned sample and an additional spelling table. |
| 3A | A fixed sample of [PolyAI BANKING77](https://huggingface.co/datasets/PolyAI/banking77) under CC BY 4.0 is mixed with written scenarios. Numbers and email addresses in bank text are masked. There was no collection from individual customers. |
| 4B | The source is the public [Cameroon Tribune](https://www.cameroon-tribune.cm/) section index. The private snapshot has 600 distinct article IDs. New items change page order, so a new crawl produces a comparable sample. Check site terms and keep excerpts private. |
| 5A | The English comparison uses [Stanford GloVe](https://nlp.stanford.edu/projects/glove/) distributed through Gensim. Unknown spellings count against coverage. The similarity comparison uses shared pairs only. |

## What needs human review

The current scores for 3A and 4B use source or scenario labels. Each project generates two local CSVs with identical 100-item samples. Give each consenting adult reader one file and the class definitions, keeping their decisions independent. Enter a class key in every decision field, save without changing IDs and rerun the agreement cell. Resolve ambiguous cases before describing the labels as validated.

For 5A, a fluent Cameroon Pidgin speaker should review `pairs.csv` and `neighbours.csv`. Record **similar** or **unrelated** for each pair and **good**, **mixed** or **wrong** for each list. If the reviewed pairs do not give 30 of each kind, replace disputed candidates and regenerate the sheet. The saved results use proposed pair labels and leave speaker ratings open.

## Classroom demonstration

Allow ten minutes per project. Spend one minute on the question, two on data provenance, three on the key computation, two on the result table or figure and two on failure cases. Use the saved outputs for the longest training cells. The notebooks are classroom experiments. No service is deployed.
