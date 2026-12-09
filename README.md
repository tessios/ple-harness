# ple-harness

An agent harness for **Physical-Engineering's Last Exam (PLE)**, the engineering benchmark
released by Google Research, built as an entry to the Kaggle hackathon
[Google – Agent Harness on Physical-Engineering's Last Exam](https://www.kaggle.com/competitions/physical-engineerings-last-exam).

The harness runs inside the competition's task container, drives a Google-sponsored model
through an OpenAI-compatible endpoint, and turns project files (drawings, specifications,
spreadsheets, IFC models) into graded engineering deliverables.

## Status

Work in progress. The repository currently holds only the license and this description;
the harness, the development-set artifacts and the run scripts are added as they are built.

## Layout (planned)

```
submission.yaml   # install / serve commands and the declared model_api
serve.py          # WebSocket entrypoint: the harness itself
artifacts/        # development-set outputs exported by eval/run.py
```

## Reference

- Benchmark paper: arXiv:2610.30537
- Reference kit: https://github.com/google-research/ple (Apache-2.0)

## License

Apache-2.0. See [LICENSE](LICENSE).
