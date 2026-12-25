# tanya-smithmzv-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m tanya_smithmzv_kit.cli --help
```

```python
from tanya_smithmzv_kit.core import TanyaSmithmzvTool

tool = TanyaSmithmzvTool()
print(tool)
```

## Layout

```
tanya_smithmzv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 tanya-smithmzv
