# LLM serving sprint trainer

A free, single-page course on serving large language models, from tokens and GPU memory to batching, the KV cache, quantization, benchmarking and scaling. No prior knowledge of inference is assumed.

**Try it:** https://pilillo.github.io/llm-serving-sprint-trainer/

## How it works

- **Learn first.** 26 short lessons in three blocks: Foundations, The serving engine, Running in production. They are plain Markdown in [`lessons/`](lessons/).
- **10-question sprints** with an explanation after every answer.
- **Spaced repetition.** Misses come back the same day, correct answers less and less often.
- **13 topic drills** with mastery bars and cheat sheets.
- **Mixed exam.** 30 questions in 40 minutes. It is a self-check, not a certification.
- Progress is saved in your browser only. No accounts and no tracking.

The bank has 195 original questions.

See also the [LLM and agent evaluation sprint trainer](https://github.com/pilillo/llm-eval-sprint-trainer).

## Run it locally

```sh
python3 -m http.server
# then open http://localhost:8000
```

## Facts and their limits

Key defaults, behaviours and published results are listed in [`facts.json`](facts.json), each with a quote from official documentation (vLLM, SGLang, NVIDIA, Kubernetes) or the original paper. Copies of the pages are not part of this repository: the check downloads them into a local `sources/` folder, which git ignores. Explanations of general concepts and the arithmetic examples are not all individually sourced, and software defaults change between versions.

```sh
python3 tools/check_facts.py .            # download any missing sources, then check
python3 tools/check_facts.py . --fetch    # download all sources again first
python3 tools/build.py . --template tools/template.html
```

Corrections and new questions are welcome: edit `course.json` or a lesson, then run the commands above.

## License

The [MIT license](LICENSE) covers the original lessons, questions and code in this repository. It does not cover the short quotations in `facts.json`, which belong to their authors and are included with a link to each source. Product names belong to their owners, and this project is not affiliated with them.
