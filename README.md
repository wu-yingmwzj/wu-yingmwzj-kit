# wu-yingmwzj-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wu_yingmwzj_kit.cli --help
```

```python
from wu_yingmwzj_kit.core import WuYingmwzjTool

tool = WuYingmwzjTool()
print(tool)
```

## Layout

```
wu_yingmwzj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wu-yingmwzj
