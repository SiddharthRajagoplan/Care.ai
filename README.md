# Care.ai

A 2023 group learning project (Group 46): a small chatbot that answers health questions, run as a Discord bot. It is not medical advice and was never a product.

## What it does

1. `preprocessing.ipynb` loads question-and-answer pairs from four public health-forum datasets (stored in files named `ehealthforumQAs.json`, `icliniqQAs.json`, `questionDoctorQAs.json`, `webmdQAs.json`) and formats each as "Question ... Answer ...". The first 29,000 pairs train the model, the rest are held out.
2. `run_experiments.sh` fine-tunes `distilgpt2` on that text with the Hugging Face `run_lm_finetuning.py` script (one epoch, batch size 2).
3. `medbot.py` loads the result and replies to messages in a Discord server. It also answers `!help`, and writes each chat to a local `Logs.txt`.
4. `Plots.ipynb` and `results.csv` hold the training curve (loss against step).

## What it does not do

- The datasets and trained model are not in this repository, so it will not run as it stands.
- It was not evaluated for correctness. A small language model can state wrong medical facts with confidence. Do not use it for real health questions.
- The chat log keeps what users type. Anyone running it should tell users and avoid storing health details.

## Run it

Not supported: the data and the trained model are not included. The code is here to read.

Licence: Apache-2.0.
