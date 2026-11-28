# CodeBench

CodeBench runs the same algorithms in C++, Java and Python on bit-identical inputs, checks that the outputs actually match, and only then measures them with each language's real benchmark harness.

Most language comparisons I came across had the same problem: different input distributions, different warm-up discipline, hand-written code in one language against a tuned standard library in another, single wall-clock timings. This is my attempt at the opposite discipline.

Apache-2.0 · Copyright 2026 Parsa Fathi

## The measurement

**Identical inputs.** Every dataset is generated from a shared SplitMix64 PRNG, implemented bit-identically in TypeScript (the reference), C++, Java and Python. For a given dataset, size and seed, all four consume the same bytes, and the FNV-1a 64 checksum of each input is compared before a result counts.

**Correctness before speed.** Each engine runs fixed verification cases plus one untimed operation on the real measured input before any timing. Checksums must match the TypeScript reference and agree across languages. A failed gate marks the result `FAILED`; those results are never ranked or averaged into a comparison.

**Real harnesses.** C++ is measured with Google Benchmark 1.9.4 (repetitions, `DoNotOptimize` sinks), Java with JMH 1.37 (warm-up iterations, forked JVM, blackhole consumers), Python with pyperf 2.10 (worker-process isolation, calibrated loops). No single-call `time.time()`.

**Raw observations.** Every repetition is stored. Statistics (median, mean ± σ, percentiles, CV, 95% t-interval) derive from those observations. Outliers are flagged with the IQR rule and kept. Instability is reported, not hidden.

**Labelled categories.** Hand-written and standard-library implementations are separate categories. `std::sort` vs `Arrays.sort` vs Timsort says as much about library engineering as about the language, so it is never silently mixed into an algorithm-only comparison.

**Optional AI, with boundaries.** The assistant receives only stored results and environment metadata, returns schema-validated structured output, and is rejected if it references variants or run ids that do not exist. It can never modify a measurement.

![CodeBench workbench](docs/assets/screenshot-workbench.png)

## The workbench

Ten views in a single-page app:

| View | What it does |
|---|---|
| Workbench | Configure experiments: algorithms, variants, dataset, sizes, seed, warm-up, repetitions, timeout. Validated before anything runs. |
| Catalog | The 20 verified variants across 6 families, with complexity, measured-op contracts and output contracts. |
| Runner | Live execution: status pipeline, real per-job progress, streaming console, cancellation. |
| Results | Every measurement with statistics. Expand a row for the observation distribution, raw observation array, harness metadata and the preserved raw harness output. |
| Compare | Scaling curves (log-log), head-to-head bars with 95% CI whiskers, relative-performance table with verification badges. |
| Regression | Baseline vs candidate with `REGRESSION / IMPROVEMENT / INCONCLUSIVE / NOT-COMPARABLE` verdicts and explicit noise reasoning. |
| History | Run history with configuration, commit SHA, logs, report generation and download. |
| Environment | Host metadata, engine availability, isolation and fairness policy, including what is unavailable rather than invented. |
| AI Insights | Structured interpretation: findings, statistical evidence, hypotheses, follow-ups, limitations, confidence. |
| Settings | Measurement defaults, regression threshold, AI provider (z-ai / Ollama / disabled). |

### Recorded runs

Configuring and launching an experiment:

![Workbench flow](docs/assets/gif-workbench.gif)

A real execution, with the serial queue, live console and progress:

![Live run](docs/assets/gif-live-run.gif)

From results to interpretation:

![Results and AI](docs/assets/gif-results-ai.gif)

## Algorithm catalog (v1.0)

| Family | Variants | Notes |
|---|---|---|
| Sorting | `merge_sort`, `quick_sort` (median-of-3, insertion cutoff), `heap_sort`, `insertion_sort` (n ≤ 4096), `std_sort` * | destructive sorts include the defensive input copy in the measured op, in every language |
| Search | `linear_search`, `binary_search`, `hash_lookup` * | mixed hit/miss query set; table construction is untimed setup |
| Data structures | `dynamic_array`, `queue_ops`, `priority_queue_ops` (hand-written heap), `pq_std` *, `hash_map_ops` * | priority queues use distinct shuffled keys so pop order is deterministic across implementations |
| Graphs | `bfs`, `dfs` (iterative), `dijkstra` | sparse digraphs (6 edges/node); Dijkstra encodes `(dist, node)` as `dist·2²⁰+node` so heap tie-breaking matches across languages |
| Strings | `naive_search`, `kmp` | fixed 32-char pattern over an A/C/G/T corpus |
| Matrix | `matmul_naive` (i-j-k), `matmul_ikj` | result buffer reset is part of the measured op everywhere |

\* standard-library category. It reflects library engineering as well as the language runtime, and is labelled separately in every view and report.

The correctness gate for all of this:

```bash
bun scripts/verify-crosslang.ts
# 20/20 variants consistent across languages, 120 checksum comparisons
```

## Quick start

Prerequisites: bun (or Node 20+), g++ with C++20 support, Python 3.12+, a JDK 21, and cmake.

The Java engine is self-contained (the JMH jars are committed under `engines/java/lib/`). The C++ engine needs Google Benchmark built once:

```bash
pip install cmake pyperf

# Temurin JDK 21 (any JDK 21 works; remember where you put it)
curl -sL -o jdk21.tar.gz "https://api.adoptium.net/v3/binary/latest/21/ga/linux/x64/jdk/hotspot/normal/eclipse"
mkdir -p ~/.local/jdk21 && tar -xzf jdk21.tar.gz -C ~/.local/jdk21 --strip-components=1
export CODEBENCH_JDK_HOME="$HOME/.local/jdk21"

# Google Benchmark v1.9.4
git clone --depth 1 --branch v1.9.4 https://github.com/google/benchmark.git .cache/benchdeps/benchmark
cmake -S .cache/benchdeps/benchmark -B .cache/benchdeps/benchmark/build \
      -DCMAKE_BUILD_TYPE=Release -DBENCHMARK_ENABLE_TESTING=OFF -DBENCHMARK_ENABLE_GTEST_TESTS=OFF
cmake --build .cache/benchdeps/benchmark/build -j"$(nproc)"
```

Or let the setup script do all of it: `bash scripts/setup-toolchain.sh`.

```bash
cp .env.example .env
bun install
bun run db:push        # SQLite schema
bun run dev            # http://localhost:3000
```

Open the workbench, pick `merge_sort` + `std_sort`, select C++/Java/Python, add sizes, press **Run now** and watch real measurements come in.

To verify everything:

```bash
bun scripts/verify-crosslang.ts   # cross-language and reference correctness gate
bash scripts/seed-one.sh 2        # optional: seed a demo experiment through the API
```

The Environment view shows live engine availability; the Runner view shows the execution console; the Results view exposes every raw observation.

## Documentation

English:

- [Architecture](docs/ARCHITECTURE.md): components, data flow, isolation policy
- [Benchmark methodology](docs/BENCHMARK_METHODOLOGY.md): warm-up, repetitions, statistics, fairness, limitations
- [Algorithm catalog](docs/ALGORITHMS.md): every variant, contract and language note
- [Results and statistics](docs/RESULTS_AND_STATISTICS.md): how to read the numbers
- [API reference](docs/API.md): every `/api/v1` endpoint with examples
- [Development guide](docs/DEVELOPMENT.md): setup, commands, adding a variant
- [AI insights](docs/AI_INSIGHTS.md): provider boundaries and validation

فارسی:

- [معرفی CodeBench](docs/fa/README_FA.md) · [نصب](docs/fa/INSTALLATION_FA.md) · [راهنمای کاربری](docs/fa/USER_GUIDE_FA.md) · [معماری](docs/fa/ARCHITECTURE_FA.md) · [روش‌شناسی بنچمارک](docs/fa/BENCHMARK_METHODOLOGY_FA.md) · [الگوریتم‌ها](docs/fa/ALGORITHMS_FA.md) · [نتایج و آمار](docs/fa/RESULTS_AND_STATISTICS_FA.md) · [هوش مصنوعی](docs/fa/AI_INSIGHTS_FA.md) · [API](docs/fa/API_FA.md) · [توسعه](docs/fa/DEVELOPMENT_FA.md) · [انتشار](docs/fa/RELEASE_FA.md) · [حق نشر](docs/fa/COPYRIGHT_FA.md)

Diagrams: [system architecture](docs/assets/architecture.svg) · [execution and verification flow](docs/assets/execution-flow.svg) · [AI boundaries](docs/assets/ai-boundaries.svg)

## Caveats

Worth reading before quoting any number from this repository:

- Timings are environment-specific. The runs here were measured on a shared 2-core virtualized machine while the web app was running. Useful for methodology and relative behaviour, not publication-grade performance data.
- Warm-up removes the easy JIT and cache effects, not machine noise. Re-run before drawing conclusions; the CV column and stability badges tell you when variation is too high.
- Standard-library results include library engineering. Java hash workloads box `Long` keys; CPython's `list.sort` is C-implemented Timsort. Those are features of the comparison, not bugs, but they have to be labelled, which CodeBench does everywhere.
- A difference only counts as a regression when it exceeds the practical threshold and the pooled run-to-run variation. Everything else is `INCONCLUSIVE`.
- Shared CI runners can verify correctness, never produce canonical timings.

## Security

The AI layer is optional (`disabled` turns it off completely) and, with Ollama, can run entirely on your machine. The model receives benchmark results and environment summaries only: no source code, no filesystem contents, no credentials. Nothing in the repository requires secrets, and the coordinator kills job process groups on timeout. See [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The short version: every algorithm change must keep the cross-language verification gate green, and measurement-semantics changes need a methodology-doc update in both English and Persian.

## Third-party components

Google Benchmark, JMH (with jopt-simple and commons-math3), pyperf, Next.js, React, Prisma, Tailwind CSS, shadcn/ui, Recharts (unused at runtime; the charts are hand-built SVG), Lucide icons, zod, TanStack Query, Zustand. Licenses and notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

```
Copyright 2026 Parsa Fathi

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```

The full text is in [LICENSE](LICENSE). Third-party components keep their original licenses and copyright notices.
