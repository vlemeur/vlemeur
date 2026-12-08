# Vincent LE MEUR

Senior Machine Learning Engineer. 8 years building and operating production ML at scale for the energy industry: a diagnostic algorithm deployed across the 56 French nuclear reactors, and a 600+ model anomaly detection pipeline covering EDF's thermal fleet (MLflow, Kubernetes, Airflow).

Since November 2026: full-time open-source portfolio on foundation models, each with benchmarked evaluations, tests and CI. Open to senior MLE roles (Paris or remote).

## Selected projects

| Project | What it does | Headline |
| --- | --- | --- |
| [hexaload](https://github.com/vlemeur/hexaload) | Day-ahead French load forecasting on RTE open data | Zero-shot time-series foundation model beats RTE's official forecast by 54% MASE (walk-forward) |
| [orphee-rex](https://github.com/vlemeur/orphee-rex) | Source-cited RAG over French nuclear operating experience (public ASNR corpus) | 0% hallucination (LLM-as-judge), sealed hold-out scored once |
| [music-workbench](https://github.com/vlemeur/music-workbench) | Local audio toolkit: stem separation, chord detection, transcription | Measured decision benchmarks on MoisesDB / URMP / MAESTRO |
| [onomatron](https://github.com/vlemeur/onomatron) | Character-level language model for French name generation | Tests, CI, eval harness, ONNX in-browser demo |

## How I build

- Benchmarks : every project ships a walk-forward or sealed hold-out evaluation, anti-leakage by construction
- Reproducible by default: uv + just, locked environments, tests and CI on every repo
- Cheap evals, real metrics: LLM-as-judge, disk-cached API calls, near-zero-cost reruns

## Find me

[LinkedIn](https://www.linkedin.com/in/vincent-le-meur-82246b84/) · vincent.lemeur@protonmail.com · Paris, France

Off-hours I am at the piano: jazz harmony,and a home studio that eventually turned into music-workbench's benchmark bench.
