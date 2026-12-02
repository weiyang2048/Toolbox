# ToolBox

```bash
pip install git+https://github.com/weiyang2048/ToolBox.git
```

Reusable signal-processing utilities with an interactive Fourier transform tutorial.

## Install

### uv (recommended)

```bash
uv sync --all-extras
```

Core only:

```bash
uv sync
```

Run commands in the project environment:

```bash
uv run pytest
uv run jupyter notebook
```

### pip

```bash
pip install -e .
```

With Jupyter support for the tutorial notebook:

```bash
pip install -e ".[notebook]"
```

Development (tests, lint):

```bash
pip install -e ".[dev]"
```

## Package layout

```
toolbox/
  fourier/
    audio.py    # FFT coefficient compression
    images.py   # 2D frequency-domain filters
    noise.py    # notch filter, spectral subtraction, SNR
  vision/       # torch image classification (requires the `vision` extra)
    data/               # folder scanning + ImageLoader Dataset
    models/             # EfficientNet wrapper (timm, b0-b7)
    transformations/    # train/test image transforms
  automation/   # browser/file automation bots (requires the `automation` extra)
    LinkedInHelper/     # saved-jobs scraper + CLI (Selenium)
    ArXivSearcher.py    # arXiv search + PDF downloads
    SeleniumInitializer.py  # Selenium login helper
    random_folder_opener.py # random folder opener + Click CLI (cli.py)
  DataZoo/      # sample and synthetic datasets for demos and tests
    market/             # FearGreed, StockIndices, Yahoo prices, Zillow data,
                        # futures board, news cloud (+ headline links; spaCy
                        # extractor via the `nlp` extra), sentiment (Fear &
                        # Greed + gold), election cycle, prediction markets
                        # (Polymarket), QuantStats indicators (quantstats extra)
    image/              # synthetic image data
  strategies.py # portfolio strategy engine: covariance/mean cleaning,
                # strategy solvers, walk-forward backtest, merged stats
  net/          # networking helpers (stdlib only)
    ssh_proxy_connect.py  # HTTP CONNECT ProxyCommand tunnel for ssh/git

  notebooks/    # Jupyter notebook utilities
    nb2pdf.py   # parameterized, import-safe notebook-to-LaTeX converter
  audio/        # transcription spot-check (requires the `audio` extra)
    transcribe_check.py # ffmpeg-decode + faster-whisper PASS/FAIL checker
```

With the vision pipeline:

```bash
pip install -e ".[vision]"
```

With the automation bots:

```bash
pip install -e ".[automation]"
```

With the QuantStats-backed market indicators:

```bash
pip install -e ".[quantstats]"
```

With the audio transcription checker:

```bash
pip install -e ".[audio]"
```

With the NLP news-cloud extractor (spaCy):

```bash
pip install -e ".[nlp]"
```

## Progress callbacks

Long-running fetches and computations — most of the `DataZoo/market`
fetchers and the strategy engine's snapshot and backtest entry points —
take an optional `progress` keyword (default `None`). When a callable
is passed, it is invoked as `progress(done, total, label)`:

- Once before the work starts, with `done == 0` (the label is `""`, or
  an opening label such as `"fetching shares outstanding"`).
- Once after each completed unit of work, in completion order — work
  that runs on a thread pool reports as its futures finish, not in
  input order.
- `total` is the number of units in the call (tickers, download
  chunks, feeds, contracts, sources, strategies, rebalances); `label`
  names the unit just completed (a ticker, a feed name, a strategy
  name, a rebalance date) and may be `""`.
- Counts always come from the work itself, never from a timer.

What a consumer can rely on:

- Results are identical with or without a callback; `progress=None`
  is exactly the no-report path. A callback may change internal
  batching — `download_close_prices` downloads in chunks of 20 so the
  counts are real — never the assembled result.
- Calls arrive one at a time, on the thread that called the function,
  so a UI callback needs no locking.
- A multi-stage build reports stage by stage: `total` can change when
  a new stage begins, and a wrapper may re-label a sub-stage's calls
  (the linked news cloud prefixes its tone stage's labels). Treat each
  distinct `total` as a fresh stage and re-baseline any rate or ETA
  estimate on it.

```python
def show(done, total, label):
    print(f"{done} of {total} · {label}")

prices = download_close_prices(tickers, progress=show)
```

## Energy market optimization (salvaged from the Optimization repo)

```
energy_optimization_challenge/  # day-ahead vs real-time bidding optimizer for wind assets
  tests/                        # unittest suite + run_tests.py
```

Requires numpy, pandas, scipy, matplotlib, seaborn, pyomo, pulp and scikit-learn
(the last four are declared in the `energy` extra: `pip install -e ".[energy]"`).

The package itself is declared in `pyproject.toml`, so it is installed
alongside `toolbox` (not just importable from a repo checkout).

Test coverage note: the suite covers market clearing, objective functions,
the optimizer, risk management and variable definitions. `data_loader` has
no test coverage — its test module (`tests/test_data_loader.py`) was never
salvaged: the source no longer exists upstream (only a compiled `.pyc`
survived in the deleted Optimization repo).

## Notebook

Open `notebooks/Stock_Indices_Walkthrough.ipynb` after installing with the `notebook` extra.

## Tests

The full suite is defined by a pinned extra set — "green" must mean the
same thing in every environment:

```bash
uv run --extra dev --extra quantstats --extra audio -m pytest
uv run --extra dev --extra quantstats --extra audio python -m unittest discover -s energy_optimization_challenge/tests -t.
```

or simply `make test-full`. Lint is `make lint` — the pinned ruff
(`ruff==0.17.3` from the `dev` extra, the same pin CI installs) running
the enforced rule set in `pyproject.toml`. The extras are not optional garnish: pytest
itself comes from `dev`, the QuantStats indicator tests fail collection
without `quantstats`, and the audio tests need `audio` — a bare
environment does not run the same suite. Verified 2026-11-21: **444
passed, 5 skipped** (the skips are the torch-gated vision tests, which
the dedicated CI job runs for real with the `vision` extra) and the
energy suite **18 tests, OK**.

`pyproject.toml`'s `testpaths` covers two suites: `tests/` (core `toolbox`
packages — `fourier`, pure numpy/scipy; `DataZoo`, whose network sources
are all mocked so the suite runs offline; its QuantStats indicator tests;
`audio`, whose CLI tests reuse a supplied transcript so no whisper
model is needed; and the pure-stdlib helpers of `vision`/`automation`) and
`energy_optimization_challenge/tests/` (needs the `energy` extra and the
GLPK solver for the risk-management tests). CI
(`.github/workflows/tests.yml`) runs both on Python 3.10–3.12. The
vision/automation tests that need the heavy optional extras skip via
`importorskip` in that job; a dedicated single-version CI job installs
`.[vision,automation]` and runs `tests/test_vision_automation.py` for
real.
