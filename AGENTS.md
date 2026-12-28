# AGENTS.md

Jupyter notebooks (Spanish, some English) teaching AWS AI/ML services and Amazon Bedrock. Python 3 with boto3/botocore >=1.44, langchain >=1.0, langchain-aws >=1.9. No test suite, linter, build or deploy step.

## Commands

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install jupyter nbconvert    # not in requirements.txt; needed for headless runs
# Run one notebook headless, from the notebook's own directory:
jupyter nbconvert --to notebook --execute <nb>.ipynb --ExecutePreprocessor.timeout=600
```

Needs AWS credentials with Bedrock model access in us-east-1. The SD 3.5 Large call uses `region_name="us-west-2"`.

## Layout

- `notebooks/amazon-bedrock-demo/` (`00_Prerequisites`, `01_Text_generation`) and `notebooks/prompt-engineering-best-practices/`: the Bedrock notebooks; the Gotchas below apply to all of them. `00_text_generation_w_bedrock` and `04_entity_extraction` read `emails/`; `01_code_generation_w_bedrock` writes `sales.csv`, a runtime artifact that is not committed.
- `play_ground.ipynb`, `play_ground.py`: empty scratch files. Leave them alone.

## Gotchas

- Claude 4.7+ rejects `temperature`, `top_p`, `top_k` (HTTP 400) on InvokeModel and Converse. Do not add them for Claude (Nova still accepts them).
- Claude 5.5 has adaptive thinking on by default, so responses start with a `thinking` (Invoke) or `reasoningContent` (Converse) block. Never read `content[0]["text"]`: filter blocks with `"text" in block` / `type == "text"`, or use `AIMessage.text` in LangChain. Streaming: only `delta.type == "text_delta"` (Invoke) or deltas containing `text` (Converse).
- With a small token budget Claude can spend it all on thinking and return no text. Haiku 5.5 accepts `"thinking": {"type": "disabled"}`; Sonnet 5.5 rejects `disabled` and needs `{"type": "between_tools"}`. Nova rejects any `thinking` field, so model-agnostic helpers must not send it.
- Nova 2 Lite must be called through an inference profile (`us.amazon.nova-2-lite-v1:0`), not the bare model ID.
- Models in use: Nova 2 Lite (Converse), Claude Haiku 5.5 (Converse or InvokeModel), Claude Sonnet 5.5 (InvokeModel) (`global.anthropic.claude-haiku-5-5`, `global.anthropic.claude-sonnet-5-5`), `stability.sd3-5-large-v1:0`, `amazon.titan-embed-g1-text-02` (the one Titan model still active). Titan Text, Claude 3.x, Claude Instant and SDXL are end of life and return `ResourceNotFoundException`.
- `crea_subtitulos.ipynb` needs a user-owned S3 bucket: keep the `s3://TU-CUENTA/...` placeholders. It also assigns a real-looking `bucket = "..."` value in the cell below; replace it with a placeholder if you touch that cell.

## Conventions

- Keep the EOL/update note at the top of each Bedrock notebook and link the official docs for every API shape; do not write request bodies from memory.
- Commit notebooks with fresh outputs, except `%pip install` cells and the SD 3.5 image cell, which stay empty to keep the repo small.

## Boundaries

- Always: run a changed notebook end to end with the `nbconvert` command above and confirm no error cells before committing.
- Ask first: adding dependencies to `requirements.txt`, changing model IDs or regions.
- Never: commit credentials, account IDs or real bucket names; add sampling parameters back for Claude 4.7+; commit `.venv` or `sales.csv`.
