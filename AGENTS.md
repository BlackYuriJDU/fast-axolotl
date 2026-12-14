# AGENTS.md

Guidance for coding agents (and people) working in this repository.

fast-axolotl is a Rust extension (PyO3, built with maturin) plus a small Python package. It provides dataset streaming readers, token packing, parallel row hashing for deduplication, and batch padding for [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) fine-tuning pipelines.

Current status: the automatic Axolotl shim is being reworked. Importing `fast_axolotl` before `axolotl` currently hides the real package (#1), and current Axolotl releases do not call the hooks the shim installs (#2). The standalone functions work independently of Axolotl.

## Commands

These match `.github/workflows/ci.yml`.

```bash
# Set up and build
uv sync --dev
uv run maturin develop --release

# Tests
uv run pytest -v --tb=short

# Python lint and format
uv run ruff format --check .
uv run ruff check .

# Rust lint and format
cargo fmt --check
cargo clippy --all-targets -- -D warnings

# Compatibility check against Axolotl (also run by .github/workflows/compatibility-tests.yml)
uv run python scripts/compatibility_test.py
```

CI runs the tests on Linux, macOS and Windows with Python 3.10 to 3.13.

## Layout

| path | what it is |
|---|---|
| `src/lib.rs` | The Rust extension, imported as `fast_axolotl._rust_ext`: format detection, streaming readers (Parquet, Arrow, Feather, CSV, JSON, JSON Lines, Hugging Face dataset directories, gzip/zstd), `pack_sequences`, `concatenate_and_pack`, `parallel_hash_rows`, `deduplicate_indices`, `pad_sequences`, `create_padding_mask` |
| `src/fast_axolotl/__init__.py` | Public Python API, Python fallbacks, and the Axolotl shim (`install()` / `uninstall()`) |
| `src/fast_axolotl/streaming.py` | Re-exports of the streaming API |
| `tests/test_fast_axolotl.py` | The test suite |
| `scripts/benchmark.py` | Benchmarks that produce `BENCHMARK.md` |
| `scripts/compatibility_test.py` | Compatibility checks that produce `COMPATIBILITY.md` |
| `docs/`, `documentation/` | Markdown docs and the MkDocs site |

## Conventions

- Python 3.10+. Ruff with line length 88 (`pyproject.toml`).
- Rust errors go through `FastAxolotlError` (thiserror) and are mapped to Python exceptions in `impl From<FastAxolotlError> for PyErr`. Invalid arguments raise `ValueError`.
- A new Rust function must be registered in the `#[pymodule]` in `src/lib.rs` and exported from `src/fast_axolotl/__init__.py`. `TestShim.test_all_exports` checks the public names.
- Add a test in `tests/test_fast_axolotl.py` for every behaviour change.

## Do not touch

- The `version` in `Cargo.toml`. CI creates a GitHub release when it changes on `main`.
- `.github/workflows/publish.yml` and release settings.
- Performance or benchmark claims in `README.md`, and `BENCHMARK.md` / `COMPATIBILITY.md` by hand. Change the scripts that generate them instead.

## Picking work

- Open issues are on the roadmap board: https://github.com/orgs/neul-labs/projects/1
- Issues labelled `agent-ready` name the files involved and have "Done when" criteria. Start there.
- Comment on the issue before you start, and link it from the PR (`Fixes #N`).
- Contribution guide: [CONTRIBUTING.md](CONTRIBUTING.md). Questions: the Q&A category in this repository's Discussions.
