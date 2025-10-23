# Installing Harmony in vLLM

## Build the latest wheel

### For macOS (local)
```bash
maturin build --release
```

### For Linux
```bash
# Build using manylinux container (ensures compatibility with most Linux distros)
docker run --rm -v $(pwd):/io ghcr.io/pyo3/maturin build --release

# The wheel will be in target/wheels/ with a name like:
# openai_harmony-0.0.4-cp38-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
```

## Extract binary for Docker container (alternative method)

If you want to use just the binary files, they're available in `target/release/` after building:

### Install macOS via binary for patching
```bash
# After running: maturin build --release
cp target/release/libopenai_harmony.dylib ../vllm/.venv/lib/python3.12/site-packages/openai_harmony/openai_harmony.abi3.so
```

## Install wheel in vLLM environment

```bash
source ../vllm/.venv/bin/activate

# Clear shell command cache to ensure we use venv executables
hash -r

pip uninstall openai-harmony -y

pip install --no-cache-dir ./target/wheels/openai_harmony-0.0.4-cp38-abi3-macosx_11_0_arm64.whl
```

## Verify fix is working

```bash
# Make sure pytest is installed in vLLM environment
pip install pytest

# Run tests (now pytest should be from the venv)
pytest -v
```
