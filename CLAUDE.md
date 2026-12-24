# CLAUDE.md

## What this is
Project page of RDMM (IROS 2025): a Llama 3 8B model fine-tuned to turn a spoken household
instruction into a plan such as `Respond('got it') | Move_To('kitchen') | Search_Person('Emma', '') | Follow()`.
The repository holds only the page and the paper (`docs/`); there is no source code.
The adapter and the dataset are on Hugging Face: `shadyy/RDMM`, `shadyy/ROBOCUP_24`.

## Files added for the replication
- `Dockerfile`: Python 3.10, torch 2.2.1, transformers 4.41.2, peft 0.11.1, auto-gptq 0.7.1
- `docker/fetch_models.sh <data>`: base model, adapter, dataset (7.1 GB, pinned revisions)
- `docker/rdmm_common.py`: item categories, data split, plan parser, metrics, prompt formats, loading
- `docker/probe_format.py`: which prompt format the adapter was trained with (development split)
- `docker/plan.py`: plan for any instruction (`--memory "..."` adds a sentence to the prompt)
- `docker/demo.py`: evaluation of the adapter and of the base model with 20 examples; exit code 0 when checks 1 and 2 pass, `STRICT=1` for all three

## Build and run
    docker build -t osrr/shadynasrat__rdmm:demo .
    ./docker/fetch_models.sh <data>
    docker run --rm --gpus all --cpus=2 -v <data>:/data:ro -v <out>:/out osrr/shadynasrat__rdmm:demo

Inference only, nothing is trained. The test set and the metric are stand-ins: those of the paper are not published.
