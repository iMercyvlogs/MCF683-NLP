# MCF683 | NLP for Neural Networks

Five Cameroonian case studies from Weeks 1 to 5. Each folder contains one Jupyter notebook. Open it on GitHub to read the saved outputs, or use the links below to jump to a project. Every handbook step has a task number, title and goal.

| Week | Notebook | Decision |
| --- | --- | --- |
| 1 | [1A · Customer reviews](Project-1A/project.ipynb) | Can a shop trust the same sentiment model across three language groups? |
| 2 | [2B · Kamtok tokenisation](Project-2B/project.ipynb) | How much does a local BPE vocabulary shorten the input? |
| 3 | [3A · Mobile money](Project-3A/project.ipynb) | Which queue should handle the message? |
| 4 | [4B · Radio archive](Project-4B/project.ipynb) | Is a neural classifier worth using for topic search? |
| 5 | [5A · Word embeddings](Project-5A/project.ipynb) | What do the nearest words tell us about this corpus? |

## Run the notebooks

Download the [repository ZIP](https://github.com/iMercyvlogs/MCF683-NLP/archive/refs/heads/main.zip), extract it and keep the folders together. The tested setup uses Python 3.12 on Linux with CPU PyTorch. From the repository root, create a virtual environment with `python3.12 -m venv .venv`, activate it with `source .venv/bin/activate`, then install the pinned packages with `python -m pip install -r requirements.txt`. The package installation needs internet access. Select this environment in a Jupyter-compatible editor. Start a fresh kernel in each project and run all cells in order. For repeatable embeddings, set PYTHONHASHSEED to 42 before starting Jupyter.

The default path uses [the included data](datasets/) without model or dataset downloads. The notebooks write local files in the ignored private folder. Setting `rebuild = True` in the setup cell switches to the source path described below. Keep all personal or restricted material out of version control.

| Project | What runs from the public copy | Optional source path |
| --- | --- | --- |
| 1A | Recalculate label agreement, all scores and error categories for 120 records using saved SST-2 predictions. | For fresh model inference, place the original course reviews.csv in private/. The contributor count, consent and independence of the labels are unknown. |
| 2B | Train all three tokenisers. Recalculate multilingual fertility using saved XLM-R pieces. | Fetch the original parallel corpus and the pinned XLM-R tokenizer. |
| 3A | Train four classifiers on 600 messages and check the stored split. | Recreate the examples from BANKING77 and written scenarios. |
| 4B | Fit the baseline and all three neural models on the 600-row feature matrix. | Use an authorised private/segments.csv with id, label and text to fit the vocabulary again and prepare blind reader sheets. |
| 5A | Train both embeddings, project 300 words and score the original candidate pairs with the included GloVe subset. | Fetch the corpus and full GloVe archive. |

See [dataset notes and attribution](datasets/README.md) for the sampling decisions, usage limits and local sources.

## Review status

A source label is a working assumption. Only actual independent readers can supply human agreement. Projects 3A and 4B retain provisional scenario and publisher labels. Each reader needs the same 100 examples and separate decision columns. The review code checks their IDs before calculating agreement. Project 4B needs the local text snapshot for this step.

The [5A pair sheet](datasets/pairs.csv) contains 10 direct ratings and 50 provisional AI assessments. The source column keeps them separate. Use **similar**, **unrelated** or **related** for an association that should be set aside. The original 30/30 comparison remains a separate baseline. Ratings of **good**, **mixed** or **wrong** belong in the private neighbour sheet. A person who has seen the proposed labels or model names should disclose this. Provisional scores are exploratory.

## Classroom demonstration

Start with the question and provenance. Run the main computation and explain the table or plot. Finish with the three failure cases and a practical limit on the result.
