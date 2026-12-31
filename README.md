# cometsherylryv-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m cometsherylryv_kit.cli --help
```

```python
from cometsherylryv_kit.core import CometsherylryvTool

tool = CometsherylryvTool()
print(tool)
```

## Layout

```
cometsherylryv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 cometsherylryv
