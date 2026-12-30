# Is It Urgent?

[Open the executed notebook in Google Colab](https://colab.research.google.com/github/mayatwito/is-it-urgent/blob/main/is-it-urgent.ipynb) · [Findings](findings.md) · [Original LangSmith screenshot](langsmith-experiments.png)

The saved outputs are ready to review without running any cells. Both experiments used the same 16 train messages from `maple-court-messages`. The remaining eight examples were uploaded as holdout and never evaluated in these experiments.

| LangSmith experiment | Exact | urgency_match | not_too_late | Early | Late |
|---|---:|---:|---:|---:|---:|
| always-now-990746a4 | 7/16 | 0.4375 | 1.00 | 9 | 0 |
| genesis-807253fd | 10/16 | 0.625 | 0.75 | 2 | 4 |

LangSmith displays exact match rates rounded to 0.44 and 0.63. The first evaluator checks equality. The second accepts equal or higher urgency in the order `no_visit < this_week < today < now`. Neither grades reply quality.

## Reproducing the experiment

1. Download [messages.csv](messages.csv) and [genesis_prompt.txt](genesis_prompt.txt). Open the notebook in a fresh Colab runtime.
2. Enable notebook access to `OPENAI_API_KEY` and `LANGSMITH_API_KEY` in Colab Secrets. The notebook defaults to AWS US at `https://aws.api.smith.langchain.com`. Use the optional `LANGSMITH_ENDPOINT` only for a different supported region. Set `LANGSMITH_WORKSPACE_ID` if the key requires an explicit workspace.
3. Run the cells in order and upload the two original files when prompted. The four evaluator tests precede the read-only connection check. The recorded run returned HTTP 200 with LangSmith SDK 0.17.0. Setup reuses matching examples and stops on conflicts.
4. The free baseline must pass before Genesis. Running Genesis again makes 16 paid OpenAI requests using gpt-4.1-mini, one per message, with the unchanged handbook and structured urgency and reply fields. Results can vary.
5. The final cell lists every mistake and downloads results.json. Repeating only that cell in the same active session makes no model calls.

The public notebook retains the executed code and measured results. Private workspace links and transient Colab upload, progress and download widgets were removed.
